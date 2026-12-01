<h1 align="center">NIXIE AI</h1>

<p align="center">
  <strong>Независимый AI-модуль и сервис генерации 3D-моделей (glTF 2.0 / GLB) по текстовому промпту для игрового движка Pixel Engine.</strong>
</p>

<p align="center">
  <a href="#-обзор">Обзор</a> •
  <a href="#-возможности">Возможности</a> •
  <a href="#-архитектура">Архитектура</a> •
  <a href="#-структура-репозитория">Структура</a> •
  <a href="#-http-api-и-cli">API и CLI</a> •
  <a href="#-roadmap">Roadmap</a> •
  <a href="docs/BLUEPRINT.md">Полный Blueprint</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.11+"/>
  <img src="https://img.shields.io/badge/FastAPI-Async_API-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Blender-4.2_LTS_(Headless)-F5792A?style=flat-square&logo=blender&logoColor=white" alt="Blender 4.2 LTS"/>
  <img src="https://img.shields.io/badge/Format-glTF_2.0_%2F_GLB-4B32C3?style=flat-square" alt="glTF 2.0 / GLB"/>
  <img src="https://img.shields.io/badge/Compute-CPU--Only_(No_Local_GPU)-222222?style=flat-square" alt="CPU-Only"/>
</p>

> [!NOTE]
> Репозиторий находится на этапе архитектуры и инициализации. Полная спецификация, промпты, дизайн DSL и чек-лист разработки лежат в [docs/BLUEPRINT.md](docs/BLUEPRINT.md).

---

## 🌟 Обзор

**Nixie AI** — автономный Python-сервис и CLI-инструмент, который по текстовому промпту (например, `Generate a low-poly wooden house with a red roof`) строит статические 3D-модели и экспортирует их сразу в двух согласованных представлениях:

- `model.gltf` + `model.bin` + `textures/*.png` (с относительными путями);
- `model.glb` — автономный бинарный контейнер из той же сцены.

Модуль работает по схеме **LLM + Headless Blender**: вся 3D-сборка, стыковка деталей, UV-развёртка, запекание текстур и экспорт происходят локально на обычном CPU без собственной видеокарты, а внешние вызовы идут только в LLM / VLM API.

---

## ✨ Возможности (проектируемые)

- **Без локальной GPU:** генерация через текстовые/мультимодальные LLM API + фоновый `Blender 4.2 LTS --background`.
- **Чистый DSL (`scene_helpers.py`):** вместо хрупкого сырого `bpy` LLM использует высокоуровневые функции со стыковкой по world bounding box (`place_on_ground`, `place_on_top`, `attach_to_side`, `add_gable_roof`, `boolean_cut`).
- **Чат-доработка моделей в ImGui-редакторе:** так как модель описывается Python-скриптом, пользователь может просить правки (*«сделай крышу острее, добавь трубу»*) и откатываться к прошлым версиям (`v1`, `v2`, ...).
- **Engine-Safe Profile & Автовалидация:** принудительная триангуляция, Y-up, пивот bottom-center `(0, 0, 0)`, обязательные `POSITION` / `NORMAL` / `TEXCOORD_0`, проверка через официальный **Khronos `glTF-Validator`**.
- **Самоисправление и VLM-критик:** авто-повтор по traceback'у (до 3 попыток) + визуальная проверка рендера 2×2 с 4 ракурсов через VLM.
- **Безопасность (AST Sandbox):** статический разбор сгенерированного кода до запуска Blender, белый список импортов, таймауты и лимит полигонов.
- **Массовая батч-генерация:** параллельный прогон списков промптов по ядрам CPU с вариациями и генерацией HTML-галереи с превью.

---

## 🏛️ Архитектура

```mermaid
flowchart LR
    Chat["Pixel Engine (ImGui Chat) / CLI"] --> API["FastAPI (Async Jobs)"]
    API --> Orch["Orchestrator (Planner -> Coder)"]
    Orch --> Sandbox["AST Sandbox"]
    Sandbox --> Blender["Headless Blender 4.2 LTS + scene_helpers"]
    Blender -->|"Traceback"| Fixer["Auto-Fixer LLM"]
    Fixer --> Sandbox
    Blender -->|"4-view Render"| Critic["VLM Visual Critic"]
    Critic -->|"Refine"| Orch
    Critic -->|"Approved"| Val["Post-Processor + Khronos glTF-Validator"]
    Val --> Out["GeneratedModels/<asset>/ (.gltf, .bin, textures/, .glb)"]
```

Архитектура построена на интерфейсе `BaseGeneratorBackend` (паттерн Strategy), поэтому позже к основному процедурному бэкенду `BlenderProceduralBackend` можно подключить `ImageTo3DBackend` (для органики и персонажей) без изменения API движка.

---

## 📁 Структура репозитория (целевая)

> Подробное назначение каждого файла описано в разделе 3 документа [docs/BLUEPRINT.md](docs/BLUEPRINT.md).

```text
Nixie-AI/
├── docs/
│   └── BLUEPRINT.md               # Полный архитектурный и инженерный гайд
├── configs/                       # YAML-конфиги моделей LLM, бюджетов и стилей
├── prompts/                       # Системные промпты (Planner, Coder, Refiner, Fixer, Critic) + few-shot примеры
├── blender_runtime/               # Скрипты, выполняемые внутри Headless Blender (scene_helpers, preview, export)
├── src/nixie_ai/
│   ├── api/                       # FastAPI роуты (/sessions, /jobs, /models, /health)
│   ├── core/                      # Orchestrator, JobManager, SQLite SessionStore, CostTracker
│   ├── llm/                       # Единый LLM/VLM клиент, загрузчик промптов, парсеры
│   ├── security/                  # AST Sandbox и ресурсные лимиты
│   ├── backends/                  # BaseGeneratorBackend, BlenderProceduralBackend, задел под ImageTo3D
│   ├── validation/                # Khronos glTF-Validator + проверки геометрии (trimesh / pygltflib)
│   └── cli/                       # Typer CLI (gen, batch, serve) и генератор HTML-галереи
├── scripts/                       # Скрипты установки инструментов и smoke-тесты Blender
├── tests/                         # Тесты sandbox, scene_helpers, glTF-экспорта и API
└── GeneratedModels/               # Выходная директория моделей (.gitignore)
```

---

## 🛠️ Стек технологий

| Компонент | Инструмент |
|---|---|
| Язык и пакетный менеджер | **Python 3.11+**, **`uv`** |
| API и валидация схем | **FastAPI**, **Uvicorn**, **Pydantic v2** |
| Хранилище сессий | **SQLite** |
| Провайдеры LLM / VLM | **`litellm`** (Gemini, Claude, GPT, DeepSeek, Ollama) |
| 3D-сборка и экспорт | **Blender 4.2 LTS** (Headless CPU) |
| Инспекция и валидация glTF | **Khronos `glTF-Validator`**, **`trimesh`**, **`pygltflib`**, **`Pillow`** |
| CLI | **`typer`**, **`rich`** |

---

## 🚀 HTTP API и CLI (целевой интерфейс)

### CLI
```bash
# Одиночная генерация модели
uv run nixie-ai gen "low-poly wooden house with a red roof" --out GeneratedModels/house_001 --textures

# Массовая генерация списка промптов на 4 воркерах CPU
uv run nixie-ai batch scripts/batch_prompts_starter.txt --workers 4 --quality draft --variations 3

# Запуск локального HTTP-сервера для Pixel Engine
uv run nixie-ai serve --host 127.0.0.1 --port 8000
```

### Основные эндпоинты для интеграции с Pixel Engine (ImGui Chat)

| Метод | Эндпоинт | Назначение |
|---|---|---|
| `GET` | `/health` | Проверка готовности сервиса, Blender и `glTF-Validator` |
| `POST` | `/sessions` | Создание новой чат-сессии |
| `POST` | `/sessions/{id}/messages` | Отправка промпта или правки модели (`202 Accepted` + `job_id`) |
| `GET` | `/jobs/{job_id}` | Polling статуса (`building` → `done`) и путей к `.gltf` / `.glb` |
| `POST` | `/sessions/{id}/rollback/{version}` | Откат к предыдущей версии модели в сессии |
| `GET` | `/models` | Каталог сгенерированных ассетов и превью |

---

## 🗺️ Roadmap

- **Фаза 0:** Инициализация `uv`-проекта, установка Blender 4.2 LTS и `glTF-Validator`, smoke-тест headless-экспорта куба.
- **Фаза 1:** Базовый DSL `scene_helpers.py`, `ast_sandbox.py`, рендер превью 2×2, CLI `nixie-ai gen`, проверка первых 15 промптов.
- **Фаза 2:** `Planner LLM`, `VLM Visual Critic`, процедурные материалы с Cycles CPU baking в `textures/*.png`, геометрические проверки.
- **Фаза 3:** FastAPI-сервер, SQLite-версионирование чата, интеграция с ImGui-чатом и glTF-загрузчиком Pixel Engine.
- **Фаза 4:** Параллельный `batch`-режим, учёт стоимости токенов и HTML-галерея ассетов.

Детальный чек-лист, черновики промптов, спецификация формата результата и список известных проблем Blender собраны в **[docs/BLUEPRINT.md](docs/BLUEPRINT.md)**.
