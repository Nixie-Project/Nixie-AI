# Nixie AI — Полный архитектурный и инженерный гайд (Master Blueprint)

> [!NOTE]
> Этот документ — самодостаточная «шпаргалка для себя из будущего» по разработке независимого AI-модуля **Nixie AI** для генерации 3D-моделей (glTF 2.0 / GLB) под игровой движок друга **Pixel Engine** (репозиторий `Nixie-Engine`). Репозиторий `Nixie-AI` живёт отдельно от C++-кода движка.

---

## 1. Контекст и философия проекта (`Nixie AI`)

### 1.1. Цели и границы ответственности
**Pixel Engine** (`Nixie-Engine`) — модульный 3D-движок и редактор сцен на C++17 / OpenGL 3.3 Core / Dear ImGui. На старте он умеет загружать `.obj` и растровые текстуры, а загрузчик glTF 2.0 / GLB и чат-панель в ImGui друг реализует на своей стороне.

**Твоя зона ответственности (`Nixie-AI`):**
- Независимый сервис + CLI для генерации и итеративного редактирования 3D-ассетов по текстовому промпту.
- Гарантированно валидный экспорт каждой модели сразу в **двух форматах** на базе одной геометрии:
  1. Распакованный `model.gltf` + `model.bin` + `textures/*.png` (с относительными путями).
  2. Автономный бинарный контейнер `model.glb` (всё внутри одного файла).
- Программная постобработка, нормализация осей/пивота, контроль полигонажа и автовалидация через Khronos `glTF-Validator`.
- Удобный HTTP API для интеграции с ImGui-чатом движка и CLI для массовой пакетной генерации.

**Что ты НЕ делаешь:**
- Не пишешь C++ код, шейдеры OpenGL, импортёр glTF или ImGui-панель.
- Не обучаешь 3D-нейросети с нуля и не собираешь многогигабайтный датасет «текст ↔ glTF» (в ТЗ `Pixel_Engine_AI_Module` прямо разрешено использовать LLM + процедурную генерацию без обучения с нуля).

### 1.2. Почему выбран подход `LLM + Headless Blender`
1. **Нулевые требования к своей GPU.** Вся 3D-сборка, UV-развёртка, запекание текстур и экспорт крутятся на обычном CPU в фоновом Blender (`--background`). Единственные внешние вызовы — обычные текстовые/мультимодальные запросы к LLM API.
2. **Копеечная себестоимость при массовой генерации («сделать как можно больше моделей»).** Одна модель стоит как 1–3 вызова текстовой LLM (доли цента или бесплатно на free-tier лимитах), в отличие от коммерческих 3D-генераторов (Meshy/Tripo/Rodin), где каждая генерация обходится примерно в \$0.20–\$0.50.
3. **Уникальная киллер-фича для чата в движке.** Потому что «исходник» модели — это читаемый Python-скрипт, пользователь в чате может итеративно дорабатывать объект (*«добавь трубу на крышу, сделай крыльцо шире и перекрась стены в тёмный дуб»*). LLM правит существующий скрипт, а не генерирует случайный меш заново.
4. **Чистая low-poly геометрия и 100% валидный glTF 2.0.** В отличие от нейросетевых marching-cubes мешей с грязной «треугольной кашей» на десятки тысяч полигонов, процедурный код строит аккуратную, лёгкую геометрию с чёткими материалами.
5. **Архитектура с заделом на будущее.** Модуль проектирования строится за единым интерфейсом бэкендов: когда понадобится генерировать органику (персонажей, животных, монстров), можно будет подключить второй бэкенд (`ImageTo3DBackend` через облачный API или арендованный GPU-воркер) без единой правки в API для движка.

---

## 2. Архитектура системы

### 2.1. Общий пайплайн генерации

```mermaid
flowchart TD
    UI["ImGui Chat / CLI / Batch Runner"] --> API["FastAPI Server (Async Jobs)"]
    API --> Orch["Pipeline Orchestrator"]
    Orch --> Router{"Backend Router"}
    Router -->|"Default (Props, Buildings, Low-Poly)"| Planner["Stage 1: Planner LLM (JSON Blueprint)"]
    Router -.->|"Future (Organics / Characters)"| Img3D["Image-to-3D Backend (Hunyuan3D / TRELLIS)"]
    Planner --> Coder["Stage 2: Coder LLM (Python + scene_helpers)"]
    Coder --> Sandbox["AST Security Sandbox"]
    Sandbox -->|"Rejected"| Fixer["Stage 3: Auto-Fixer LLM"]
    Sandbox -->|"Passed"| Blender["Headless Blender 4.2 LTS (CPU)"]
    Blender -->|"Runtime Traceback"| Fixer
    Fixer -->|"Retry (max 3)"| Sandbox
    Blender -->|"Success + 4-view Render"| Critic{"Stage 4: VLM Visual Critic"}
    Critic -->|"Defects Found (max 1-2 loops)"| Coder
    Critic -->|"Approved"| Post["Post-Processor & Normalizer"]
    Post --> Validator["Khronos glTF-Validator"]
    Validator -->|"Valid"| Output["GeneratedModels/<asset_id>/ (gltf, bin, textures, glb)"]
    Validator -->|"Schema Error"| Fixer
```

### 2.2. Асинхронный цикл генерации и чат-правок (`sequenceDiagram`)

```mermaid
sequenceDiagram
    actor User as Пользователь (в Pixel Engine)
    participant Engine as Pixel Engine (ImGui + C++ HTTP)
    participant API as Nixie AI (FastAPI)
    participant Worker as Pipeline Worker
    participant LLM as LLM / VLM API
    participant Blender as Headless Blender

    User->>Engine: Вводит "low-poly wooden house with a red roof"
    Engine->>API: POST /sessions/{id}/messages (prompt)
    API-->>Engine: 202 Accepted { job_id, status: "queued" }

    loop Polling каждые 500-1000 ms (не блокируя Render Loop)
        Engine->>API: GET /jobs/{job_id}
        API-->>Engine: { status: "building", step: "running_blender", progress: 0.55 }
    end

    Worker->>LLM: Planner -> Coder (генерация скрипта)
    LLM-->>Worker: script_v1.py
    Worker->>Blender: blender -b --python runner.py
    Blender-->>Worker: model.gltf + model.glb + preview_grid.png
    Worker->>LLM: VLM Critic (проверка preview_grid.png)
    LLM-->>Worker: OK (или список правок -> повторный цикл)
    Worker->>Worker: Khronos glTF-Validator + сохранение версии v1

    Engine->>API: GET /jobs/{job_id}
    API-->>Engine: { status: "done", gltf_path, glb_path, assistant_reply, stats }
    Engine->>Engine: Загружает model.glb в Viewport и пишет ответ в чат

    User->>Engine: Пишет "Добавь каменную трубу и сделай крышу острее"
    Engine->>API: POST /sessions/{id}/messages (mode: "refine")
    API->>Worker: Загружает script_v1.py + новый промпт -> генерит script_v2.py
    Worker-->>API: model.glb (v2)
    API-->>Engine: { status: "done", version: 2, glb_path }
```

### 2.3. Паттерн `Strategy` для расширяемости бэкендов

Чтобы движок друга вообще не знал, *каким именно* способом внутри сгенерирована 3D-модель, вся генерация прячется за абстрактным базовым классом:

```python
# src/nixie_ai/backends/base.py
from abc import ABC, abstractmethod
from pathlib import Path
from pydantic import BaseModel

class GenerationRequest(BaseModel):
    prompt: str
    session_id: str
    style_preset: str = "low_poly_stylized"
    poly_budget: int = 5000
    generate_textures: bool = False
    previous_script: str | None = None
    previous_blueprint: dict | None = None

class GenerationArtifact(BaseModel):
    asset_dir: Path
    gltf_path: Path
    glb_path: Path
    preview_path: Path | None = None
    script_used: str | None = None
    blueprint_used: dict | None = None
    triangle_count: int
    vertex_count: int
    material_count: int
    assistant_message: str

class BaseGeneratorBackend(ABC):
    name: str

    @abstractmethod
    async def generate(self, req: GenerationRequest, work_dir: Path) -> GenerationArtifact:
        """Создает валидные model.gltf (+ bin/textures) и model.glb в work_dir."""
        ...
```

Реализации:
- **`BlenderProceduralBackend`** (основная сейчас) — Planner → Coder → AST Sandbox → Headless Blender + `scene_helpers.py` → VLM Critic → Validator.
- **`ImageTo3DBackend`** (задел на будущее) — Text → Image (Flux/SDXL) → Image-to-3D (Hunyuan3D 2.1 / TRELLIS / Meshy API) → Mesh Decimator & Normalizer → Validator.

---

## 3. Полная структура репозитория `Nixie-AI`

Репозиторий ведётся **отдельно** от `Nixie-Engine`, чтобы Python-зависимости, окружение Blender и промпты не засоряли C++-сборку.

```text
Nixie-AI/
├── pyproject.toml                   # Зависимости (uv / poetry / pip), CLI entrypoints, ruff/pytest конфиг
├── .env.example                     # Шаблон ключей API, пути к Blender и лимитов
├── .gitignore
├── Dockerfile                       # Опциональный CPU-контейнер с Python + Blender 4.2 LTS + gltf-validator
├── README.md                        # Быстрый старт, команды запуска CLI и сервера
│
├── docs/
│   └── BLUEPRINT.md                 # Этот документ (архитектурный и инженерный гайд)
│
├── configs/
│   ├── default.yaml                 # Настройки моделей LLM, таймауты, poly_budget, пути
│   └── styles.yaml                  # Пресеты стилей (low_poly_stylized, voxel_like, realistic_pbr)
│
├── prompts/                         # Все системные промпты и примеры вынесены из Python-кода
│   ├── planner_system.md            # Роль архитектора: раскладывает промпт в JSON-чертёж деталей
│   ├── coder_system.md              # Роль Blender-инженера + справочник API scene_helpers.py
│   ├── refiner_system.md            # Инструкции по точечному изменению существующего скрипта в чате
│   ├── fixer_system.md              # Инструкции по починке Python-трейсбеков и ошибок валидации
│   ├── critic_system.md             # Чек-лист визуального критика по 4-ракурсному рендеру
│   └── few_shot_examples/           # Эталонные пары "промпт -> скрипт" для повышения качества LLM
│       ├── 01_wooden_house.py
│       ├── 02_pine_tree.py
│       ├── 03_medieval_well.py
│       └── 04_wooden_crate.py
│
├── blender_runtime/                 # Код, который импортируется и выполняется ВНУТРИ Blender Python
│   ├── __init__.py
│   ├── runner.py                    # Точка входа для `blender -b --python runner.py -- ...`
│   ├── scene_helpers.py             # Главный DSL поверх bpy (примитивы, стыковка, UV, бейк, экспорт)
│   ├── preview_render.py            # Рендер 4 ракурсов (Front/Side/Back/Iso) в сетку 2x2 на CPU
│   ├── procedural_materials.py      # Процедурные нодовые шейдеры (wood, stone, brick, roof_tiles)
│   └── export_profile.py            # Жёсткие настройки glTF/GLB экспорта под Pixel Engine
│
├── src/
│   └── nixie_ai/
│       ├── __init__.py
│       ├── config.py                # Pydantic Settings (.env + default.yaml)
│       ├── main.py                  # Точка входа FastAPI + lifespan
│       │
│       ├── api/                     # HTTP слой для Pixel Engine (ImGui чата)
│       │   ├── routes_health.py
│       │   ├── routes_sessions.py   # Создание сессии, отправка сообщений, история, rollback
│       │   ├── routes_jobs.py       # Статус асинхронных задач генерации
│       │   ├── routes_models.py     # Список готовых моделей и их метаданных
│       │   └── schemas.py           # Request/Response DTO
│       │
│       ├── core/                    # Оркестрация, память сессий, очередь задач
│       │   ├── orchestrator.py      # Основной state machine: Plan -> Code -> Run -> Critic -> Validate
│       │   ├── job_manager.py       # Фоновые задачи (asyncio / ProcessPoolExecutor) + статусы
│       │   ├── session_store.py     # SQLite-хранилище сессий чата и версий скриптов (v1, v2, ...)
│       │   └── cost_tracker.py      # Учёт токенов, стоимости генераций и времени выполнения
│       │
│       ├── llm/                     # Абстракция над провайдерами LLM
│       │   ├── client.py            # Единый клиент (LiteLLM или свой адаптер Gemini/OpenAI/Anthropic)
│       │   ├── prompt_loader.py     # Сборка промптов + автогенерация доки из scene_helpers.py
│       │   └── parsers.py           # Извлечение Python-кода из markdown-блоков и JSON из ответа
│       │
│       ├── security/                # Защита хоста от произвольного кода LLM
│       │   ├── ast_sandbox.py       # AST-проверка импортов, запрещённых вызовов и атрибутов
│       │   └── resource_limits.py   # Таймауты, лимит полигонов и памяти
│       │
│       ├── backends/                # Стратегии генерации
│       │   ├── base.py
│       │   ├── blender_procedural.py
│       │   └── future_img23d.py     # Заглушка/интерфейс под будущий Image-to-3D
│       │
│       ├── validation/              # Постобработка и проверки качества
│       │   ├── gltf_validator.py    # Обёртка над официальным Khronos glTF-Validator CLI
│       │   ├── geometry_checks.py   # Проверки через trimesh/pygltflib (NaN, Y-up, bbox, URI)
│       │   └── postprocessor.py     # Фиксы мелких несоответствий (метаданные, очистка)
│       │
│       └── cli/                     # Утилиты командной строки
│           ├── app.py               # Typer CLI: `nixie-ai gen`, `nixie-ai batch`, `nixie-ai serve`
│           ├── batch_runner.py      # Массовая параллельная генерация из списка промптов
│           └── gallery_builder.py   # Сборка локальной HTML-галереи с превьюшками моделей
│
├── scripts/                         # Вспомогательные скрипты разработки
│   ├── install_tools.ps1            # Установка Blender / glTF-Validator под Windows
│   ├── smoke_test_blender.py        # Проверка, что Blender headless корректно экспортирует куб в glb
│   └── batch_prompts_starter.txt    # Стартовый набор из 50 игровых промптов для прогона
│
├── tests/
│   ├── test_ast_sandbox.py          # Проверка блокировки os.system, open, eval, __subclasses__
│   ├── test_scene_helpers.py        # Тесты внутри Blender на геометрию, пивоты и стыковку
│   ├── test_gltf_export.py          # Валидация выходных .gltf/.bin/.glb
│   └── test_api_flow.py             # Интеграционные тесты FastAPI с моком LLM
│
└── GeneratedModels/                 # Выходная директория по умолчанию (добавить в .gitignore)
```

---

## 4. Технологический стек и окружение (CPU-only / без GPU)

### 4.1. Рекомендуемый стек

| Компонент | Инструмент | Зачем нужен |
|---|---|---|
| Язык и пакетный менеджер | **Python 3.11+**, **`uv`** | Быстрая установка зависимостей, строгая типизация, удобные CLI. |
| Веб-сервер / API | **FastAPI** + **Uvicorn** + **Pydantic v2** | Асинхронный HTTP API, автодокументация OpenAPI (`/docs`) — удобно тестировать до готовности UI друга. |
| База сессий и задач | **SQLite** (через `aiosqlite` или `sqlite3`) | Ноль настройки, хранит историю чата, версии скриптов (`v1`, `v2`), пути к ассетам. |
| Клиент LLM | **`litellm`** (или официальные SDK `google-genai` + `openai`) | Позволяет менять модели в 1 строчку конфига: Gemini, Claude, GPT, DeepSeek, локальный Ollama. |
| 3D-движок сборки | **Blender 4.2 LTS** (Headless) | Бесплатный, стабильный, встроенный glTF 2.0 экспортёр (Khronos-maintained), работает на CPU. |
| Геометрический контроль | **`trimesh`**, **`pygltflib`**, **`numpy`**, **`Pillow`** | Инспекция glTF/GLB без запуска Blender, подсчёт треугольников, проверка bbox и текстур. |
| Официальный валидатор | **Khronos `glTF-Validator`** (бинарник CLI) | Эталонная проверка стандарта glTF 2.0 (возвращает JSON с ошибками и предупреждениями). |
| CLI | **`typer`** + **`rich`** | Красивые прогресс-бары для батч-генерации сотен моделей. |

### 4.2. Стратегия выбора LLM (экономия + качество)

Разделяй задачи между дешёвыми и умными моделями:

| Стадия пайплайна | Требования к модели | Рекомендуемый класс моделей |
|---|---|---|
| **Planner** (раскладка промпта на части и размеры) | Логика, пространственное мышление | Средняя/сильная модель (Gemini Flash/Pro, GPT-4o-mini/4o, DeepSeek) |
| **Coder / Refiner** (написание кода на DSL `scene_helpers`) | Точный Python без галлюцинаций API | **Сильная coding-модель** (Claude Sonnet, Gemini Pro, DeepSeek-V3/R1, GPT-4o) |
| **Auto-Fixer** (исправление traceback) | Быстрое чтение ошибки и правка строки | Быстрая/дешёвая модель (или та же coding-модель с коротким контекстом) |
| **VLM Critic** (анализ картинки 2×2) | Хорошее vision-понимание геометрии | Мультимодальная модель (Gemini Flash/Pro, GPT-4o, Claude Sonnet) |

> [!TIP]
> Для **массовой генерации** сотен ассетов можно ввести два режима:
> - `quality=draft` (без Planner и без VLM-критика — 1 запрос к быстрой модели): идеально для простых пропсов (ящики, бочки, камни, заборы) за доли копейки.
> - `quality=hero` (полный цикл Planner + Coder + VLM-критик): для сложных или ключевых ассетов (дома, таверны, техника, башни).

### 4.3. Установка и нюансы запуска Headless Blender

1. Ставь именно **Blender 4.2 LTS** (фиксированная версия критична: между Blender 3.x и 4.x поменялось API материалов `Principled BSDF` и настройки glTF-экспортёра!).
2. **Windows:** `winget install BlenderFoundation.Blender.LTS` (или скачать portable ZIP, что ещё удобнее — можно положить путь в `.env`, например `BLENDER_BIN=C:/tools/blender-4.2.0/blender.exe`).
3. **Linux / Docker:**
   - Ставится без GUI-зависимостей или с минимальным `libx11` / `libgl` в headless-образе (`nytimes/blender` или официальный tarball с `blender.org`).
4. **Команда запуска:**
   ```bash
   blender --background --factory-startup --python-exit-code 1 --python blender_runtime/runner.py -- --script /path/to/model.py --out /path/to/output_dir
   ```
   - `--factory-startup` — гарантирует чистый старт без пользовательских аддонов и настроек.
   - `--python-exit-code 1` — заставляет Blender возвращать ненулевой код выхода при любой Python-ошибке (по умолчанию Blender может вернуть `0`, даже если скрипт упал!).

> [!WARNING]
> Для рендера превьюшек в headless-режиме без монитора/X11 используй рендерер **`BLENDER_WORKBENCH`** (мгновенно, ~0.2–0.5 сек на CPU, идеально для проверки силуэта и стыковки) или **`CYCLES` на CPU** (1–3 сек при низких семплах `samples=16` для проверки цветов и текстур). Движок **EEVEE** на сервере без дисплея/OpenGL-контекста часто падает с ошибкой!

---

## 5. Спецификация glTF 2.0 / GLB и «Engine-Safe Profile» под Pixel Engine

По ТЗ от разработчика Pixel Engine требуются оба формата результата, при этом сам движок находится в активной разработке (OpenGL 3.3, базовые диффузные текстуры + color tint). Поэтому **Nixie AI** должен соблюдать строгий «безопасный профиль» совместимости.

### 5.1. Структура папки результата

Для каждой модели создаётся отдельная папка (формат из ТЗ + опциональные служебные файлы):

```text
GeneratedModels/
└── house_001/
    ├── model.gltf           # JSON-описание сцены (относительные пути!)
    ├── model.bin            # Бинарные массивы вершин, нормалей, UV, индексов
    ├── textures/            # Создаётся, если у модели есть текстуры
    │   ├── wood.png
    │   └── roof.png
    ├── model.glb            # Автономный бинарник (JSON + bin + images внутри)
    └── .nixie/              # Служебные артефакты AI-модуля (движку читать не обязательно)
        ├── script.py        # Воспроизводимый Blender-скрипт
        ├── blueprint.json   # План от Planner LLM
        ├── preview.png      # Сетка 2x2 рендеров с 4 ракурсов
        ├── validation.json  # Отчёт Khronos glTF-Validator
        └── meta.json        # Промпт, версия, кол-во треугольников, время, стоимость
```

> [!IMPORTANT]
> Складывай служебные файлы (`script.py`, `preview.png`, `meta.json`) в подпапку `.nixie/` внутри папки модели (или в отдельную рабочую директорию), чтобы при сканировании папки `GeneratedModels/` движок друга видел чистую структуру строго по ТЗ.

### 5.2. Связи внутри glTF 2.0 (памятка для валидации и отладки)

- **Геометрия:** `Scene → Node → Mesh → Primitive → Accessor → BufferView → Buffer (model.bin)`
- **Материалы:** `Primitive.material → Material → pbrMetallicRoughness.baseColorTexture → Texture → Image (textures/*.png) + Sampler`
- **Два формата — одна модель:** `.glb` НЕ генерируется отдельной нейросетью. В Blender (или через `glTF-Transform` / `pygltflib`) сначала проверяется сцена, затем вызывается `export_gltf(format='GLTF_SEPARATE')` и следом `export_gltf(format='GLB')` из **той же самой** сцены в памяти.

### 5.3. «Engine-Safe Profile» (правила совместимости с C++/OpenGL движком)

Даже если друг ещё не дописал поддержку сложных фич glTF (инстансинга, скининга, PBR-карт нормалей, сжатия), модели от Nixie AI должны открываться у него без падений:

1. **Оси и система координат:** строго Right-Handed, **Y-up**, `+Z` вперёд (стандарт glTF 2.0). Blender внутри работает в Z-up, но при экспорте с `export_yup=True` сам корректно поворачивает координаты и **применяет все трансформации (`Ctrl+A`)** до экспорта.
2. **Единицы и масштаб:** `1 unit = 1 meter`. Обычные пропсы ~0.3–2.0 м, дом ~3–8 м.
3. **Пивот (Origin):** всегда в нижней центральной точке Bounding Box `(0, 0, 0)` — т.е. `min_y == 0.0`, центр по `X` и `Z` в `0.0`. Тогда при спавне модели в редакторе Pixel Engine она стоит ровно на земле, а не проваливается на половину роста под пол.
4. **Только треугольники:** принудительная триангуляция всех мешей перед экспортом (`primitive.mode == 4` / `TRIANGLES`). Никаких n-гонов и квадов.
5. **Обязательные атрибуты вершин:** `POSITION` (`VEC3`, `FLOAT`), `NORMAL` (`VEC3`, `FLOAT`), `TEXCOORD_0` (`VEC2`, `FLOAT` — создавать даже для нетекстурированных моделей, чтобы C++ загрузчик не падал на отсутствующем буфере UV!), и `indices` (`UNSIGNED_SHORT` или `UNSIGNED_INT`).
6. **Без Draco и экзотических расширений:** `export_draco_mesh_compression_enable=False`. Не использовать `KHR_materials_transmission`, `KHR_texture_basisu` (KTX2) и т.п. — только базовый glTF 2.0 Core + обычные `.png`.
7. **Материалы для этапа без полного PBR:** обязательно заполнять `pbrMetallicRoughness.baseColorFactor` (RGBA `[0..1]`), а при наличии текстур — `baseColorTexture` со ссылкой на `textures/*.png`. Тогда даже простой diffuse-шейдер друга сразу покажет правильные цвета.
8. **Опция «Single Merged Mesh» vs «Hierarchy»:** предусмотреть флаг в конфиге экспорта (`merge_meshes: bool = False`). На раннем этапе разработки импортёра другу может быть проще, если вся модель — один/несколько простых мешей без глубокой вложенности нод и отрицательных скейлов.
9. **Относительные URI:** в `model.gltf` пути должны быть строго вида `"uri": "model.bin"` и `"uri": "textures/wood.png"`, никаких `C:\Users\...` или `file:///`.

### 5.4. Автоматический чек-лист валидации (Gatekeeper перед отдачей модели)

Перед тем как пометить задачу `done`, Python-валидатор проверяет:
- [ ] `gltf_validator` вернул `issues.numErrors == 0` для **обоих** файлов (`model.gltf` и `model.glb`).
- [ ] Все файлы, на которые ссылаются `buffers[].uri` и `images[].uri`, физически существуют на диске по относительным путям.
- [ ] Нет `NaN` / `Inf` в координатах и нормалях; длина нормалей ≈ `1.0`.
- [ ] Модель не пустая (`triangle_count > 0`) и укладывается в `poly_budget` (например, ≤ 10 000 треугольников для low-poly).
- [ ] Bounding box не нулевой и не гигантский (например, все габариты в разумных пределах `0.05 м .. 100 м`), `min_y` в районе `0.0` (допуск `1e-3`).

---

## 6. Ядро качества: дизайн `blender_runtime/scene_helpers.py` (DSL поверх `bpy`)

### 6.1. Почему DSL — это главный секрет качества
Если заставить LLM писать голый `bpy` (`bpy.ops.mesh.primitive_cube_add`, `bmesh`, ручное переключение режимов `EDIT/OBJECT`, `bpy.context.active_object`, ручная матрица поворотов и ноды ShaderNodeTexImage):
- LLM постоянно путает Blender 3.x и 4.x;
- забывает сбрасывать активное выделение и ломает контекст;
- строит висящие в воздухе или провалившиеся друг в друга детали, потому что не считает `bounding_box` руками.

Поэтому мы пишем свой чистый, предсказуемый модуль `scene_helpers.py` (250–400 строк), а в промпт LLM даём **только документацию к этому DSL** и разрешаем использовать `math`, `random` и функции `scene_helpers` (при необходимости — базовый `bmesh`).

### 6.2. Проектируемый API `scene_helpers.py`

> [!TIP]
> Важный принцип координат внутри `scene_helpers.py`: пусть LLM работает в естественных метрах, а все функции стыковки (`place_on_ground`, `place_on_top`, `align_to_side`) сами считают мировые bounding box'ы объектов (`obj.bound_box` после `view_layer.update()`). Это убирает 80% геометрических багов!

Ниже — целевая архитектура функций, которые нужно реализовать в `blender_runtime/scene_helpers.py`:

#### А. Инициализация и коллекции
- `reset_scene()` — удаляет все дефолтные объекты (куб, камеру, свет), чистит осиротевшие `meshes`, `materials`, `images`.
- `create_group(name: str)` — создаёт коллекцию для логической группировки деталей (например, `"Walls"`, `"Roof"`, `"Windows"`).

#### Б. Строительные примитивы и low-poly заготовки
Все функции возвращают объект-обёртку или `bpy.types.Object`, сразу с применённым именем и опциональным материалом:
- `add_box(name, size=(1, 1, 1), location=(0, 0, 0), rotation_deg=(0, 0, 0), material=None, bevel_width=0.0)`
- `add_cylinder(name, radius=0.5, depth=1.0, segments=12, location=(0, 0, 0), rotation_deg=(0, 0, 0), material=None)`
- `add_cone(name, radius1=0.5, radius2=0.0, depth=1.0, segments=12, location=(0, 0, 0), material=None)`
- `add_sphere(name, radius=0.5, segments=12, rings=8, location=(0, 0, 0), material=None)`
- `add_gable_roof(name, width, length, height, overhang=0.15, thickness=0.08, material=None)` — готовая двускатная крыша с правильными свесами (то, на чём LLM на сыром `bpy` ошибается чаще всего!).
- `add_hip_roof(name, width, length, height, overhang=0.15, material=None)` — четырёхскатная крыша.
- `add_stairs(name, width, total_height, total_depth, steps=6, material=None)` — готовая лестница с точными ступенями.
- `add_arch(name, width, height, depth, thickness=0.2, segments=8, material=None)` — арка для мостов, окон, ворот.
- `add_pipe_or_beam(name, points: list[tuple], radius=0.05, segments=6, material=None)` — труба/ветка/перила/кабель по ломаной линии точек.
- `add_lowpoly_foliage(name, radius=1.0, detail=1, seed=42, flatten_z=0.8, material=None)` — стилизованная крона дерева/куста на основе `icosphere` со случайным смещением вершин.
- `add_lowpoly_rock(name, size=(1, 1, 0.7), detail=2, roughness=0.3, seed=42, material=None)` — камень/булыжник с плоскими гранями (`flat shading`).

#### В. Умное пространственное позиционирование (Killer Feature)
```python
def get_world_bbox(obj) -> tuple[Vector, Vector]:
    """Возвращает (min_xyz, max_xyz) объекта в мировых координатах."""
    bpy.context.view_layer.update()
    corners = [obj.matrix_world @ Vector(corner) for corner in obj.bound_box]
    xs = [c.x for c in corners]
    ys = [c.y for c in corners]
    zs = [c.z for c in corners]
    return Vector((min(xs), min(ys), min(zs))), Vector((max(xs), max(ys), max(zs)))

def place_on_ground(obj, z_ground: float = 0.0):
    """Ставит нижнюю грань объекта ровно на z_ground."""
    bmin, _ = get_world_bbox(obj)
    obj.location.z += (z_ground - bmin.z)

def place_on_top(obj, target_obj, offset_z: float = 0.0, align_xy: bool = True):
    """Ставит obj ровно сверху на target_obj без зазора и пересечения."""
    t_min, t_max = get_world_bbox(target_obj)
    o_min, o_max = get_world_bbox(obj)
    if align_xy:
        t_center = (t_min + t_max) * 0.5
        o_center = (o_min + o_max) * 0.5
        obj.location.x += (t_center.x - o_center.x)
        obj.location.y += (t_center.y - o_center.y)
    obj.location.z += (t_max.z - o_min.z) + offset_z
```
Дополнительно в этом же блоке:
- `attach_to_side(obj, target_obj, side="front"|"back"|"left"|"right", inset=0.0, offset=(0, 0))` — пристыковывает дверь, окно, фару или вывеску к нужной стене/грани цели с заданным заглублением (`inset=0.01`, чтобы не было Z-fighting и зазоров).
- `mirror_object(obj, axis="X", center=(0, 0, 0))` — создаёт симметричную копию (колёса, окна, ставни, колонны) с нормальной пересчитанной ориентацией нормалей.
- `array_linear(obj, count, step=(1.0, 0.0, 0.0))` — забор, шпалы, ступени, колоннада.
- `array_radial(obj, count, radius, center=(0, 0, 0), align_to_center=True)` — ножки круглого стола, зубья шестерёнки, башенные зубцы.

#### Г. Модификаторы и обработка геометрии
- `apply_bevel(obj, width=0.02, segments=1)` — снимает жёсткую фаску (сильно улучшает вид low-poly моделей, даёт блики на рёбрах).
- `boolean_cut(target_obj, cutter_obj, remove_cutter=True)` — вырезает проёмы (окна, двери, колодцы), сразу применяет модификатор, удаляет `cutter_obj` и пересчитывает нормали (`normals_make_consistent`).
- `set_shading(obj, smooth=False, auto_smooth_angle_deg=35.0)` — `flat` для кристаллов/low-poly, `smooth` с острыми рёбрами для цилиндров/труб.
- `decimate_if_needed(obj, max_tris)` — страховка от превышения бюджета полигонов.

#### Д. Материалы, UV и экспорт
- `make_material(name, color=(0.8, 0.8, 0.8, 1.0), roughness=0.7, metallic=0.0, texture_style=None, color_secondary=None)`
  - Поддерживает как чистый PBR-цвет (Уровень 1), так и процедурный шаблон (`"wood"`, `"brick"`, `"stone"`, `"roof_shingles"`, `"fabric"` — Уровень 2).
- `assign_material(obj, mat)` — назначает материал на объект (очищая пустые слоты).
- `finalize_and_export(output_dir: str, asset_name: str = "model", generate_textures: bool = False, merge_meshes: bool = False)`:
  1. Применяет все модификаторы, конвертирует всё в Mesh.
  2. Применяет Scale/Rotation (`bpy.ops.object.transform_apply(location=False, rotation=True, scale=True)`).
  3. Проверяет и чинит нормали (`normals_make_consistent(inside=False)`).
  4. Центрирует общий пивот модели в `(0, 0, 0)` по низу общего bounding box (чтобы модель стояла на `0` по вертикали).
  5. Делает триангуляцию (`Triangulate` с сохранением нормалей/UV).
  6. Если у меша отсутствует `UVMap`, вызывает быструю `smart_project` развёртку (чтобы в glTF всегда был `TEXCOORD_0`).
  7. Если `generate_textures=True`, запекает процедурные материалы на CPU в `textures/*.png` и переподключает их как `Image Texture` перед экспортом.
  8. Экспортирует в `<output_dir>/model.gltf` (`export_format='GLTF_SEPARATE'`, `export_texture_dir='textures'`, `export_yup=True`, `export_apply=True`, `export_materials='EXPORT'`).
  9. Экспортирует из той же сцены `<output_dir>/model.glb` (`export_format='GLB'`, `export_yup=True`, `export_apply=True`).
  10. Сохраняет статистику в `<output_dir>/.nixie/stats.json` (треугольники, вершины, материалы, итоговый bbox).

---

## 7. Мультиагентный пайплайн, промпты и чат-итерации

### 7.1. Четыре стадии работы над одной моделью

#### Стадия 1: `Planner LLM` (JSON-чертёж)
**Зачем:** если просить LLM сразу писать Python-код, она на середине скрипта забывает пропорции и крыша оказывается шире/уже стен. Сначала дешёвая LLM составляет компактный инженерный чертёж в JSON:
```json
{
  "asset_name": "wooden_house",
  "target_dimensions_m": {"width": 4.0, "depth": 5.0, "height": 4.2},
  "style": "low_poly_stylized",
  "palette": {
    "foundation_stone": [0.35, 0.35, 0.38, 1.0],
    "wall_wood": [0.55, 0.35, 0.18, 1.0],
    "roof_red": [0.72, 0.16, 0.14, 1.0],
    "window_glass": [0.45, 0.72, 0.85, 1.0],
    "door_dark_wood": [0.28, 0.16, 0.08, 1.0]
  },
  "parts": [
    {"id": "foundation", "shape": "box", "size": [4.2, 5.2, 0.4], "relation": "on_ground"},
    {"id": "main_walls", "shape": "box", "size": [4.0, 5.0, 2.4], "relation": "on_top:foundation"},
    {"id": "roof", "shape": "gable_roof", "overhang": 0.25, "height": 1.5, "relation": "on_top:main_walls"},
    {"id": "chimney", "shape": "box", "size": [0.5, 0.5, 1.4], "relation": "embedded_in:roof, offset_x=1.0"},
    {"id": "door", "shape": "box+frame", "size": [0.9, 0.15, 1.8], "relation": "attach:main_walls, side=front"},
    {"id": "windows", "count": 4, "relation": "attach:main_walls, sides=[left,right]"}
  ]
}
```

#### Стадия 2: `Coder LLM` (генерация скрипта на `scene_helpers`)
Получает:
- `coder_system.md` (правила, API `scene_helpers.py`, версия Blender 4.2 LTS, ограничения sandbox);
- 2–3 релевантных примера из `few_shot_examples/`;
- JSON-чертёж от Planner + оригинальный промпт пользователя.
Возвращает чистый Python-скрипт, который **не вызывает** `finalize_and_export` сам (либо вызывает в самом конце — лучше, чтобы `runner.py` всегда вызывал экспорт и рендер превью сам, а скрипт пользователя только строил сцену).

#### Стадия 3: `Execution + Auto-Fixer` (до 3 попыток)
1. Скрипт проходит `ast_sandbox.py`. Если найдена запрещённая конструкция — возвращаем сообщение об ошибке в `Fixer LLM`.
2. Запускается Headless Blender. Если код возврата `!= 0`, парсим последние строки `stderr` + сам скрипт и отдаём в `Fixer LLM` с просьбой вернуть исправленный скрипт целиком.
3. Максимум 3 попытки; при провале — честная ошибка пользователю с логом.

#### Стадия 4: `VLM Visual Critic` (опционально для `quality=hero`)
1. `preview_render.py` рендерит 4 ортогонально-перспективных ракурса модели:
   - Front-3/4, Back-3/4, Left, Top-Iso
   - и склеивает их через `Pillow` в одну картинку `preview_grid.png` (например, `1024x1024`, 4 квадранта с подписями ракурсов).
2. Мультимодальная VLM смотрит на `preview_grid.png` + исходный промпт и отвечает строго в JSON:
```json
{
  "passed": false,
  "score": 6,
  "issues": [
    "Дверь парит на 0.3м выше фундамента и не достаёт до порога.",
    "Правое окно частично утоплено в крышу."
  ],
  "fix_instructions": "Опустить дверь до верхней границы foundation (z=0.4) и сдвинуть окна ниже на 0.2м."
}
```
3. Если `passed == false` и `score < 8`, `Refiner LLM` получает текущий скрипт + `fix_instructions` и делает 1–2 уточняющих прохода. Это кардинально поднимает качество без участия человека!

### 7.2. Черновики системных промптов

#### Черновик `prompts/coder_system.md`
```markdown
Ты — 3D Technical Artist, пишущий Python-скрипты для Blender 4.2 LTS.
Твоя задача — построить детализированную, пропорциональную 3D-модель строго с помощью модуля `scene_helpers`.

ПРАВИЛА:
1. Используй ТОЛЬКО разрешённые импорты: `import math`, `import random`, `import scene_helpers as sh`.
2. НЕ импортируй `os`, `sys`, `subprocess`, `pathlib`, `socket`, `urllib`, `bpy` (если задача решается через `sh`). Запрещено работать с файлами и сетью.
3. В начале скрипта всегда вызывай `sh.reset_scene()`.
4. НЕ вызывай `sh.finalize_and_export()` — экспорт и рендер выполнит обёртка.
5. Все объекты должны быть логически состыкованы! Не задавай координаты Z «на глаз», если можно использовать `sh.place_on_ground(obj)` и `sh.place_on_top(upper, lower)` и `sh.attach_to_side(...)`.
6. Старайся избегать «одного примитива вместо объекта»: добавляй мелкие детали (порог, наличники окон, дымоход, доски, заклёпки, фаски `apply_bevel`), чтобы low-poly модель выглядела как качественный игровой ассет.
7. Проверяй масштаб: 1 единица = 1 метр. В Blender ось высоты — Z (экспортёр сам переведёт сцену в Y-up для glTF).
8. Выводи ТОЛЬКО один блок ```python ... ``` без лишних пояснений до или после.

СПРАВОЧНИК API `scene_helpers`:
{{AUTO_GENERATED_API_DOCS}}
```

> [!TIP]
> Трюк для надёжности: `{{AUTO_GENERATED_API_DOCS}}` лучше генерировать автоматически при старте приложения через `inspect.signature` и `__doc__` из реального `scene_helpers.py`. Тогда документация в промпте **никогда** не разойдётся с реальным кодом!

#### Черновик `prompts/critic_system.md`
```markdown
Ты — строгий Lead 3D Artist в игровой студии. Тебе дано 4 ракурса сгенерированной 3D-модели (Front-3/4, Back-3/4, Side, Top-Iso) и исходный запрос пользователя.
Оцени визуальное качество:
1. Соответствует ли силуэт и ключевые элементы промпту?
2. Есть ли висящие в воздухе детали (floating geometry)?
3. Нет ли грубых пересечений (Z-fighting, окна внутри крыши, перекошенные пропорции)?
4. Читаются ли цвета/материалы, достаточно ли мелких деталей?

Верни строго JSON без markdown-обёртки:
{"passed": bool, "score": int (1..10), "issues": [str], "fix_instructions": str}
Ставь passed=true, только если score >= 8 и нет грубых дефектов стыковки.
```

### 7.3. Как работает чат-доработка модели (`Refiner`)

Для поддержки диалога в ImGui-чате движка в `SQLite` хранится таблица `sessions`:
- `session_id` (UUID)
- `current_version` (int)
- `history` (список сообщений чата)
- В таблице `versions`: `(session_id, version, prompt, script_code, blueprint_json, asset_dir, glb_path, preview_path)`

Когда пользователь пишет новое сообщение в уже существующей сессии:
1. Если модель классифицируется (быстрой LLM или эвристикой) как **правка текущей модели** (*«сделай крышу зеленой»*, *«увеличь окна»*, *«добавь забор вокруг дома»*), запускается `refiner_system.md`:
   - На вход подаются: `current_script` (полный рабочий код прошлой версии) + последние 3–5 реплик чата + новая инструкция.
   - LLM возвращает обновлённый `script_v{N+1}.py`, сохраняя всё остальное нетронутым.
2. Если пользователь просит **новый объект** (*«теперь сделай средневековый колодец»*) или жмёт «Новый чат» — создаётся новая папка ассета / новая сессия.
3. Если правка получилась неудачной — пользователь всегда может откатиться на `v{N-1}` одной кнопкой (`POST /sessions/{id}/rollback/{version}`).

---

## 8. Безопасность исполнения сгенерированного кода (AST Sandbox)

LLM иногда может сгенерировать опасный или кривой код (случайно импортировать `os`, попытаться записать файл, запустить бесконечный цикл или создать сферу с 5 миллионами полигонов и повесить компьютер).

### 8.1. Статический AST-валидатор до запуска Blender

Перед передачей любого скрипта в Blender прогоняем его через `ast.parse()` в `src/nixie_ai/security/ast_sandbox.py`:

```python
import ast

ALLOWED_IMPORTS = {"math", "random", "scene_helpers", "bmesh", "mathutils"}
FORBIDDEN_CALLS = {"eval", "exec", "compile", "open", "__import__", "getattr", "setattr", "delattr", "globals", "locals", "vars"}
FORBIDDEN_ATTRS = {"__subclasses__", "__bases__", "__mro__", "__class__", "__globals__", "__builtins__", "__code__"}

class SandboxViolation(Exception):
    pass

def validate_generated_script(source_code: str) -> None:
    try:
        tree = ast.parse(source_code)
    except SyntaxError as e:
        raise SandboxViolation(f"SyntaxError: {e}") from e

    for node in ast.walk(tree):
        if isinstance(node, ast.Import):
            for alias in node.names:
                root_pkg = alias.name.split(".")[0]
                if root_pkg not in ALLOWED_IMPORTS:
                    raise SandboxViolation(f"Forbidden import: {alias.name}")

        elif isinstance(node, ast.ImportFrom):
            root_pkg = (node.module or "").split(".")[0]
            if root_pkg not in ALLOWED_IMPORTS:
                raise SandboxViolation(f"Forbidden import from: {node.module}")

        elif isinstance(node, ast.Call):
            if isinstance(node.func, ast.Name) and node.func.id in FORBIDDEN_CALLS:
                raise SandboxViolation(f"Forbidden function call: {node.func.id}")

        elif isinstance(node, ast.Attribute):
            if node.attr in FORBIDDEN_ATTRS:
                raise SandboxViolation(f"Forbidden attribute access: {node.attr}")
```

### 8.2. Ограничение ресурсов при выполнении
1. **Таймаут процесса:** `subprocess.run(..., timeout=60)` (или `120` сек, если включен Cycles baking текстур). Если процесс повис (бесконечный `while` внутри сгенерированного скрипта) — убиваем дерево процессов и отправляем ошибку в `Fixer LLM`.
2. **Полигональный предохранитель в `scene_helpers.py`:** внутри хелперов при каждом добавлении геометрии/модификаторе проверять суммарное число вершин сцены; если перевалило, например, за `200_000` (например, LLM в цикле сделала `array_linear(count=50000)`), бросать `RuntimeError("Polygon safety limit exceeded")`.

---

## 9. Текстуры: 3 уровня эволюции

По ТЗ текстуры **не обязательны для первого MVP**, поэтому вводим их поэтапно:

### Уровень 1 (MVP, Неделя 1): Чистые PBR-материалы без картинок
- Каждая часть модели получает отдельный материал с `baseColorFactor`, `roughnessFactor`, `metallicFactor`.
- Примеры: `WoodWalls`, `RedRoof`, `StoneFoundation`, `WindowGlass`.
- Внутри папки модели лежат только `model.gltf`, `model.bin`, `model.glb` (без `textures/`).
- *Плюс:* работает мгновенно, идеально смотрится для stylized / low-poly графики, гарантированно поддерживается даже простейшим шейдером.

### Уровень 2 (Неделя 3): Процедурные материалы Blender + Baking в `textures/*.png`
- В `blender_runtime/procedural_materials.py` заранее пишем библиотеку красивых нодовых материалов Blender:
  - `wood_planks` (текстура досок + лёгкий разброс оттенка)
  - `brick_wall` (кирпичная кладка с раствором)
  - `cobblestone` (камень / булыжник)
  - `roof_tiles` (черепица)
  - `grass_ground` / `rusty_metal`
- **Критически важный момент:** glTF 2.0 **не понимает** процедурные ноды Blender (`ShaderNodeTexNoise`, `ShaderNodeTexBrick`) — при экспорте без запекания модель станет белой/однотонной!
- Поэтому перед экспортом `scene_helpers.py` делает **Diffuse Color Baking** через `CYCLES` CPU в картинку `1024x1024` (или `512x512` для экономии памяти), сохраняет её в `textures/<mat_name>.png`, подменяет ноду материала на `ShaderNodeTexImage` и только после этого экспортирует `.gltf` и `.glb`.
- В итоге движок получает честную UV-развёртку (`TEXCOORD_0`) и реальные PNG-файлы в `textures/`, точно как на схеме в ТЗ!

### Уровень 3 (На вырост): AI-генерация 2D-текстур
- Если нужны уникальные рисованные текстуры (руны, вывеска таверны, картина, особая кожа): дёргается дешёвый Image API (Flux Schnell / SDXL) с промптом `seamless tileable texture of ...`, сохраняется в `textures/`, и вешается на материал.

---

## 10. HTTP API контракт (FastAPI) для ImGui-чата Pixel Engine

Сервер поднимается локально по умолчанию на `http://127.0.0.1:8000` (конфигурируется). Все длинные операции работают **асинхронно**, чтобы C++-движок никогда не фризил рендер кадра на 15–30 секунд в ожидании ответа.

### 10.1. Эндпоинты

| Метод | URL | Назначение |
|---|---|---|
| `GET` | `/health` | Проверка, что сервис жив, Blender и `glTF-Validator` найдены. |
| `POST` | `/sessions` | Создать новую чат-сессию (можно передать `style_preset`, `output_root`). |
| `POST` | `/sessions/{session_id}/messages` | Отправить промпт (генерация новой модели или правка текущей). Возвращает `202` + `job_id`. |
| `GET` | `/jobs/{job_id}` | Получить прогресс и результат задачи (`queued` / `planning` / `coding` / `building` / `critiquing` / `validating` / `done` / `failed`). |
| `GET` | `/sessions/{session_id}/history` | Список сообщений чата и версий моделей в этой сессии. |
| `POST` | `/sessions/{session_id}/rollback/{version}` | Откатиться к прошлой версии модели в чате и переключиться на её `.glb`/`.gltf`. |
| `GET` | `/models` | Каталог всех сгенерированных ассетов с путями, размерами и путём к `preview.png` (удобно показывать превью прямо в ImGui Content Browser). |

### 10.2. Примеры JSON-запросов и ответов

#### `POST /sessions/{session_id}/messages`
Request:
```json
{
  "prompt": "Generate a low-poly wooden house with a red roof",
  "mode": "auto",
  "quality": "hero",
  "generate_textures": true,
  "poly_budget": 4000
}
```
Response (`202 Accepted`):
```json
{
  "job_id": "job_9f42c1a0",
  "session_id": "sess_01",
  "status": "queued"
}
```

#### `GET /jobs/{job_id}` (в процессе)
```json
{
  "job_id": "job_9f42c1a0",
  "status": "building",
  "step_label": "Собираю геометрию в Blender...",
  "progress": 0.55,
  "attempt": 1
}
```

#### `GET /jobs/{job_id}` (готово — `status: "done"`)
```json
{
  "job_id": "job_9f42c1a0",
  "status": "done",
  "progress": 1.0,
  "version": 1,
  "assistant_reply": "Готово! Создан low-poly деревянный дом с красной двускатной крышей, трубой и крыльцом (642 треугольника).",
  "assets": {
    "asset_dir": "GeneratedModels/house_001",
    "gltf_path": "GeneratedModels/house_001/model.gltf",
    "glb_path": "GeneratedModels/house_001/model.glb",
    "preview_path": "GeneratedModels/house_001/.nixie/preview.png"
  },
  "stats": {
    "triangles": 642,
    "vertices": 418,
    "materials": 5,
    "bounds_meters": [4.5, 4.1, 5.4],
    "elapsed_sec": 14.2
  }
}
```

> [!NOTE]
> Когда друг будет прикручивать это со стороны C++ (через `cpp-httplib` или `libcurl`), ему нужно делать HTTP-запросы в фоновом `std::thread` и прокидывать готовый `glb_path` в основной поток рендера через уже существующий в Pixel Engine `EventSystem`!

---

## 11. Батч-генерация («сделать как можно больше моделей»)

Раз нужно нагенерировать целую библиотеку ассетов для игры/тестов, кроме чат-сервера сразу делай мощный CLI-режим:

```bash
# Одиночная генерация
uv run nixie-ai gen "low-poly medieval stone well with wooden bucket" --out GeneratedModels/well_001 --textures

# Массовая генерация по списку промптов (в 4 параллельных процесса Blender)
uv run nixie-ai batch scripts/batch_prompts_starter.txt --workers 4 --quality draft --variations 3 --out GeneratedModels/
```

### Ключевые фичи Batch Runner (`src/nixie_ai/cli/batch_runner.py`)
1. **Параллелизм по CPU-ядрам:** пока одни модели ждут ответа от LLM API (`asyncio`), готовые скрипты параллельно исполняются в `ProcessPoolExecutor` через пул процессов Blender. На 8-ядерном CPU в режиме `draft` реально собирать 15–30 моделей в минуту.
2. **Вариации (`--variations N`):** для каждого промпта автоматически добавляются модификаторы (`seed` в скрипте, слегка разные пропорции/сорта деревьев/камней/домов), чтобы одним промптом `"low-poly pine tree"` получить 5 разных ёлок для леса!
3. **Resume после сбоя:** если на 120-й модели отключился интернет или закончились лимиты API, повторный запуск пропускает уже успешно свалидированные папки.
4. **Контроль бюджета:** параметр `--max-cost-usd 2.0` останавливает батч до превышения лимита токенов.
5. **Автогенерация локальной HTML-галереи (`gallery_builder.py`):** после завершения батча скрипт собирает `GeneratedModels/gallery.html` со всеми `preview.png`, числом треугольников, статусом валидации и кнопкой фильтрации — за 2 минуты можно глазами отсеять брак и отобрать лучшие модели в движок.

---

## 12. Идеи развития на будущее (Backlog фич)

1. **Умный гибридный роутер (`BlenderProcedural` vs `ImageTo3D`):**
   - Классификатор на входе решает: если запрос про мебель, здания, заборы, транспорт, оружие, простые деревья/камни — идёт через быстрый бесплатный Blender-пайплайн; если запрос про *«реалистичный дракон»* или *«персонаж-рыцарь со сложной бронёй»* — направляется в подключённый в будущем `ImageTo3DBackend` (Hunyuan3D / TRELLIS / Meshy API).
2. **Генератор целых сцен / уровней (Scene Layout JSON):**
   - Пользователь пишет: *«Сгенерируй небольшую лесную поляну с лагерем: костёр, палатка, 5 сосен и камни»*.
   - Модуль генерит не один слитый меш, а либо набор отдельных ассетов + `scene_layout.json` с координатами/поворотами для расстановки сущностей прямо в `SceneSystem` движка Pixel Engine!
3. **Локальная база удачных скриптов (RAG / Few-shot Memory):**
   - Каждый удачный скрипт, который прошёл VLM-критика с оценкой `>= 8` (или получил лайк от пользователя в чате), сохраняется в векторный/текстовый индекс. Перед генерацией новой модели по похожему запросу `Coder LLM` подтягивает 2 самых близких эталонных скрипта — качество растёт экспоненциально с количеством генераций.
4. **Библиотека переиспользуемых деталей (Kitbashing):**
   - Набор готовых мини-модулей (окно со ставнями, ручка двери, колесо телеги, фонарь, череп, бочка), которые `scene_helpers.py` умеет импортировать как детали в новые модели.
5. **Оффлайн-режим на локальной LLM:**
   - Так как используется абстракция `litellm`, при желании достаточно указать `model: "ollama/qwen2.5-coder:14b"` — и весь генератор работает полностью без интернета.
6. **LOD-экспорт (Level of Detail):**
   - Автоматическая генерация `model_lod0.glb` (полная), `model_lod1.glb` (50% треугольников через `Decimate`), `model_lod2.glb` (20%) — пригодится другу, когда в движке появятся большие уровни.

---

## 13. Пошаговый Roadmap (Фазы 0–4)

### Фаза 0: Разведка и настройка окружения (1 день)
- [ ] Создать базовую структуру репозитория `Nixie-AI` и проинициализировать Python 3.11+ через `uv init`.
- [ ] Установить **Blender 4.2 LTS** и скачать бинарник **Khronos `glTF-Validator`**.
- [ ] Написать `scripts/smoke_test_blender.py`: скрипт создаёт куб с материалом в headless Blender, экспортирует `.gltf` + `.bin` + `.glb` и прогоняет оба файла через `glTF-Validator`.
- **Критерий готовности (DoD):** одна команда в терминале создаёт валидные `model.gltf` и `model.glb`, оба проходят `glTF-Validator` с `0 errors`.

### Фаза 1: `scene_helpers.py` и первый генератор из CLI (3–4 дня)
- [ ] Написать базовый `blender_runtime/scene_helpers.py` (сброс, базовые формы, крыша, `place_on_ground`, `place_on_top`, `attach_to_side`, `boolean_cut`, `make_material`, `finalize_and_export`).
- [ ] Написать `blender_runtime/preview_render.py` (4 ракурса на Workbench CPU + склейка `2x2` в Pillow).
- [ ] Написать `src/nixie_ai/security/ast_sandbox.py` и покрыть тестами (`pytest`).
- [ ] Собрать базовый оркестратор (`Coder` → `Sandbox` → `Blender` → `Auto-Fixer` → `Validator`) и команду `nixie-ai gen "..."`.
- [ ] Прогнать первые 15 тестовых промптов (включая `Generate a low-poly wooden house with a red roof`) и посмотреть результат в [gltf-viewer.donmccurdy.com](https://gltf-viewer.donmccurdy.com/).
- **DoD:** 80%+ из 15 промптов собираются с 1–3 попыток без ручных правок и корректно отображаются во внешнем вьювере.

### Фаза 2: Качество, Planner + VLM-критик и текстуры (4–5 дней)
- [ ] Добавить `Planner LLM` (JSON-чертёж до написания кода) и `few_shot_examples/` (4–5 эталонных скриптов).
- [ ] Подключить `VLM Visual Critic` по `preview_grid.png` (цикл исправления дефектов).
- [ ] Реализовать Уровень 2 текстур (`procedural_materials.py` + Cycles CPU diffuse baking в `textures/*.png`).
- [ ] Написать геометрические чекеры (проверка `min_y == 0`, треугольников, `TEXCOORD_0`, относительных путей).
- **DoD:** модели с флагом `--textures` создают полноценную папку `textures/*.png`, а VLM-критик реально отлавливает и чинит парящие/пересекающиеся детали.

### Фаза 3: FastAPI-сервер и чат-редактирование (3–4 дня)
- [ ] Поднять `SQLite` хранилище сессий и версий скриптов (`session_store.py`).
- [ ] Реализовать эндпоинты `/sessions`, `/messages` (`mode=generate|refine`), `/jobs/{id}`, `/rollback/{version}`, `/models`.
- [ ] Протестировать через Swagger UI (`/docs`) сценарий: *создать дом → добавить трубу → перекрасить крышу → откатить на шаг назад*.
- [ ] Собрать архив из 5–10 разнообразных тестовых моделей (с текстурами и без) и передать другу вместе со ссылкой на OpenAPI-документацию для отладки C++ импортёра и ImGui-чата.
- **DoD:** HTTP API стабильно обслуживает цепочки правок в фоне, возвращает валидные пути, а движок друга успешно грузит тестовые `.glb` / `.gltf`.

### Фаза 4: Массовая генерация и полировка (2–3 дня)
- [ ] Реализовать `nixie-ai batch` с `ProcessPoolExecutor`, вариациями и трекингом стоимости/токенов.
- [ ] Сделать `gallery_builder.py` для генерации `gallery.html` с превью.
- [ ] Прогнать пакет из 50–100 стартовых игровых промптов, наполнить `few_shot_examples` лучшими результатами.
- **DoD:** воспроизводимый конвейер для быстрой штамповки больших пачек игровых ассетов.

---

## 14. Шпаргалка по граблям (Troubleshooting & Gotchas)

Сохрани этот список, чтобы не тратить часы на отладку известных проблем Blender и glTF:

1. **Z-up (Blender) против Y-up (glTF / OpenGL):**
   - Внутри скриптов Blender вверх — это ось **`+Z`**. При экспорте флаг `export_yup=True` сам переворачивает модель в систему `+Y` вверх.
   - *Грабли:* если не сделать `transform_apply(rotation=True, scale=True)` перед экспортом, при неединичном масштабе или иерархии родительских объектов оси и нормали могут разъехаться.
2. **Вывернутые нормали после `Boolean` или отрицательного `Scale`:**
   - Модификатор `Boolean` и зеркалирование через `scale.x = -1` выворачивают полигоны наизнанку — в OpenGL с включённым Backface Culling стены становятся прозрачными!
   - *Решение:* внутри `finalize_and_export` и `boolean_cut` всегда вызывать `bmesh.ops.recalc_face_normals(bm, faces=bm.faces)` (или `bpy.ops.mesh.normals_make_consistent(inside=False)`).
3. **Различия API между версиями Blender:**
   - В Blender 4.0+ в `Principled BSDF` убрали/переименовали некоторые входы (например, `Specular` стал `Specular IOR Level`, поменялся `Subsurface`).
   - *Решение:* жёстко зафиксировать **Blender 4.2 LTS**, прописать это в `coder_system.md` и спрятать создание материалов внутрь `scene_helpers.py`, чтобы LLM вообще не трогала ноды напрямую.
4. **Падение `EEVEE` в headless-режиме:**
   - На серверах и в контейнерах без X11/Wayland движок EEVEE падает при попытке создать OpenGL-контекст.
   - *Решение:* для `preview_render.py` использовать `BLENDER_WORKBENCH` или `CYCLES` (device=`CPU`), для запекания текстур — только `CYCLES` (device=`CPU`).
5. **Абсолютные пути в `model.gltf`:**
   - Если сохранять текстуру во временную папку `/tmp/wood.png` и экспортировать в `GeneratedModels/house_001/`, экспортёр пропишет относительный путь вида `../../tmp/wood.png`, что сломает переносимость.
   - *Решение:* сначала `bpy.data.images[...].filepath_raw` сохранять прямо в `<output_dir>/textures/wood.png` (или использовать `export_texture_dir='textures'` при экспорте из корректной рабочей папки) и проверять это в `geometry_checks.py`.
6. **Утечка датаблоков и замедление при долгом процессе:**
   - Если не перезапускать процесс Blender, а жить в одном долгом процессе, память засоряется `bpy.data.meshes` и `images`.
   - *Решение:* на каждую генерацию запускать отдельный чистый процесс `blender --background --factory-startup ...` (старт Blender занимает ~0.3–0.6 сек, зато изоляция 100%).
7. **Блокировка C++ рендер-потока при интеграции:**
   - Даже если твой сервер асинхронный, друг может по невнимательности дёрнуть `httplib::Client::Post(...)` прямо в главном цикле ImGui, и окно движка «зависнет» на 15 секунд. Заранее напомни ему про фоновый поток и polling раз в 500 мс.
8. **Отсутствие `TEXCOORD_0` ломает самописные загрузчики:**
   - Многие учебные C++ парсеры glTF ожидают, что у каждого примитива есть `POSITION`, `NORMAL` и `TEXCOORD_0`, и падают с `nullptr` / `out_of_range`, если `TEXCOORD_0` нет.
   - *Решение:* в `finalize_and_export` всегда гарантировать наличие UV-слоя (даже если текстур нет) и включённую галочку `export_texcoords=True`.
