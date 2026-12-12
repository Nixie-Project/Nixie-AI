# Nixie AI — Complete Architecture, File-by-File Breakdown & Team Playbook (v2)

> [!NOTE]
> This document is the **single source of truth and engineering playbook** for our two-engineer AI team (**Lead AI Engineer** and **Teymur**).
> Its goals are: (1) to explain what **every single file** in the repository does from entry point to `.glb` export, (2) to serve as the blueprint for rebuilding the entire codebase cleanly from scratch layer by layer, and (3) to coordinate parallel tasks with zero merge conflicts.

---

## 1. Introduction, Team Roles & v2 Philosophy

### 1.1. Scope and Boundary with the Game Engine
**Nixie AI** (`Nixie-AI`) is a standalone Python service and CLI tool that generates and iteratively edits static 3D assets from text prompts for the C++ game engine **Nixie Engine / Pixel Engine** (C++17 / OpenGL 3.3 Core / Dear ImGui).

**Clear separation of responsibilities:**
- **What our team builds (`Nixie-AI`):** accepts text prompts or chat edits → generates 3D scene code via LLMs → builds geometry safely on CPU → normalizes, validates, and outputs a **guaranteed Engine-Safe package** (`model.gltf` + `model.bin` + optional `textures/*.png`, plus `model.glb` and `.nixie/preview.png`) → serves it over a **FastAPI HTTP API** and **Typer CLI**.
- **What we do NOT build:** C++ engine code, OpenGL shaders, the C++ glTF importer, or the ImGui UI panel (those live on the engine side).

### 1.2. Why Rebuild from Scratch with Architecture v2
Our initial prototype proved two important things:
1. The end-to-end `Typer CLI + FastAPI + DB + LiteLLM + Headless Blender + pygltflib/trimesh` pipeline works reliably on CPU.
2. However, a pure Blender pipeline showed two structural bottlenecks when driven by LLMs:
   - LLMs frequently misalign parts or forget boolean cuts (e.g., roofs sinking onto well bases, solid cylinders instead of hollow wells), and each Blender restart costs ~6–7 seconds;
   - Detecting part intersections in Blender is only possible visually or via a VLM.

In **v2**, we keep the clean modular architecture of the prototype and design the system from Day 0 as a **Hybrid Dual-Backend (`Sculta` + `Blender`)** behind one unified `BaseGeneratorBackend` contract:
- **The router picks (or the user picks in ImGui chat)** the best 3D builder for each prompt;
- **Both backends pass through the same shared Post-Processor and Validator**, so the C++ engine receives the **exact same output format** whether a model was built by Sculta in 0.5s or by Blender in 7s.

### 1.3. Team Roles (2 AI Engineers)
- **Lead AI Engineer:** owns core contracts (`BaseGeneratorBackend`, FastAPI DTOs, Postgres/SQLite schema, `AssetStorage`, `BackendRouter`), orchestration (`Orchestrator`, `JobManager`), `ScultaBackend`, `PostProcessor` (unpacking `.glb` → `.gltf + .bin`, auto-generating `TEXCOORD_0`), cloud deployment (Hugging Face Spaces `app.py` + `packages.txt` + `requirements.txt`, optional `Dockerfile`, `X-API-Key`), integration tests, and PR reviews.
- **Teymur (AI Engineer #2):** owns the LLM layer (`prompt_loader`, `parsers`, `client`, system prompts & few-shot libraries), security (`ast_sandbox`), geometry validation (`geometry_checks`, `gltf_validator`), `blender_runtime` (`scene_helpers`, procedural texture baking, `preview_render`), CLI utilities, and unit test coverage.

### 1.4. Finalized Free Cloud Stack (\$0/month from Day 0)

| Layer | Team Choice (Free Tier) | Free Tier Limits & Details |
|---|---|---|
| **Compute / Runtime** | **Hugging Face Spaces (`Gradio` SDK + mounted FastAPI)** *(alternative pure-Docker Sculta-only host: Render Free)* | **2 vCPU + 16 GB RAM** free with no credit card (`CPU Basic`, port `7860`, sleeps after 48h idle). Runs FastAPI API + `/ui` test panel via `gr.mount_gradio_app`; system deps via `packages.txt`. Scales cleanly later without code rewrites to **Oracle Cloud Always Free** (4 ARM vCPU / 24 GB RAM) or a multi-core VPS / worker pool (stateless API + Postgres `jobs` table) |
| **Database** | **Supabase (`supabase.com`)** — PostgreSQL | **500 MB** DB (~60k+ model versions), free with no credit card. Local `pytest` uses automatic SQLite fallback. Keep-alive ping via `GET /health` (`SELECT 1`) prevents 7-day Free-tier auto-pause |
| **3D Asset Storage** | **Supabase Storage** *(S3 API via `boto3`)* | **1 GB** free (~3,000 low-poly models or ~300–600 with textures), no credit card. Easily switchable to **Cloudflare R2 (10 GB)** later via `S3_*` env vars |
| **Team Secrets** | **Doppler** (`nixie-ai / dev` and `prod`) | Free for up to 5 members. Locally run via `doppler run -- ...`; on HF Spaces synced to Space Secrets |
| **LLM / VLM Providers** | **Google AI Studio (Gemini)** → **NVIDIA NIM Free** | Automatic `NIXIE_LLM_FALLBACKS` / `NIXIE_CRITIC_FALLBACKS` cascade on `429 RateLimit` (`Gemini 3.8→2.5` → `NVIDIA NIM`) |
| **HTTP API Auth** | **`X-API-Key`** (`NIXIE_SERVER_API_KEY`) | Shared secret header from the C++ engine (required on public HF Space; disabled locally when empty) |
| **Logs & LLM Analytics** | Local structured logs + `.nixie/` + DB | No external tracing services: attempts, elapsed time, and errors are saved in `meta.json` and `versions` |
| **Task Tracker & CI** | Checkboxes in [`docs/ARCHITECTURE.md`](file:///c:/Users/user/Documents/GitHub/Nixie-AI/docs/ARCHITECTURE.md) + local `ruff`/`pytest` | Tasks are tracked directly in Section 6; every PR is verified locally with `ruff` + `pytest` before pushing |

*(See Section 6 for the full module ownership matrix and task checklists `LEAD-01..07` and `TEYMUR-01..08`.)*

### 1.5. Day 0 Service Setup Checklist

Setup order before starting Sprint 1 (all secrets live in **Doppler**, so Teymur receives them automatically without sharing `.env` files):

1. **Supabase (`supabase.com`) — PostgreSQL (500 MB) + S3 Storage (1 GB) in one project (no card):**
   - Create project `nixie-ai` (close to your team's region) and disable `Grant API access to new tables automatically`.
   - **Database:** click **Connect** → copy **Transaction pooler** URI → set **`DATABASE_URL`**.
   - **Storage:** open **Storage → New bucket** `nixie-ai-assets` (enable **Public bucket**) → **Project Settings → Storage** → copy **S3 Endpoint** (`S3_ENDPOINT_URL`), **Region** (`S3_REGION`), and generate **S3 Access Keys** (`S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`).
   - Set **`NIXIE_STORAGE_BACKEND=s3`**, **`S3_BUCKET=nixie-ai-assets`**, **`S3_PUBLIC_BASE_URL=https://<project_ref>.supabase.co/storage/v1/object/public/nixie-ai-assets`**.
2. **LLM Keys (Free Tiers):**
   - **Google Gemini (`aistudio.google.com`):** **`GEMINI_API_KEY`**.
   - **NVIDIA NIM (`build.nvidia.com`):** **`NVIDIA_NIM_API_KEY`** (free developer fallback tier).
3. **Hugging Face (`huggingface.co`) — Free Space Hosting (no card, deployed in Sprint 2):**
   - Create a new **Public Space** → SDK: **Gradio** (Template: **Blank**), Hardware: **CPU Basic (2 vCPU · 16 GB RAM · Free)**, Storage Bucket OFF, Dev Mode OFF.
   - In Sprint 2 (`LEAD-07`), add **`NIXIE_SERVER_API_KEY`** and production secrets from Doppler `prod` into Space Settings → Variables and secrets.
4. **Doppler Sync (`dashboard.doppler.com`):**
   - Upload secrets (`doppler secrets upload .env`) and invite Teymur to the `nixie-ai` project. Both engineers run everything locally with `doppler run -- uv run ...`.

---

## 2. Nixie-AI v2 Architecture (Hybrid Dual-Backend: Sculta + Blender)

### 2.1. End-to-End Generation Pipeline

```mermaid
flowchart TD
    Client["Pixel / Nixie Engine (ImGui Chat) or Typer CLI"] --> API["FastAPI Server (routes_sessions / routes_jobs)"]
    API --> JM["JobManager (async background tasks)"]
    JM --> Orch["PipelineOrchestrator (State Machine + SessionStore)"]

    Orch --> First{"Session empty (v0) or explicit backend?"}
    First -->|"Yes (1 LLM call)"| Router{"BackendRouter (auto | sculta | blender)"}
    First -->|"No (follow-up turn)"| Turn["Unified Single-Shot LLM (Intent + Plan + Code in 1 call)"]
    Turn -->|"chat_only"| ChatReply["Text-only assistant reply (skip 3D build)"]
    Turn -->|"refine (same backend)"| Switch{"Execute on Backend"}
    Turn -->|"new_asset / cross-backend switch"| Router

    Router --> Switch

    Switch -->|"Sculta (architecture, props, CSG)"| ScultaLLM["Single-Shot Plan+Code LLM (Sculta-Pipe)"]
    ScultaLLM --> ScultaRun["sculta eval --scene --strict --critique"]
    ScultaRun -->|"Syntax / Manifold / Critique Error"| ScultaFix["Fixer LLM (up to 3 attempts)"]
    ScultaFix --> ScultaRun
    ScultaRun -->|"model.glb + preview.png"| Post["Shared Post-Processor (GLB -> glTF+bin, TEXCOORD_0, pivot min_y=0)"]

    Switch -->|"Blender (organics, PNG textures)"| BlLLM["Single-Shot Plan+Code LLM (scene_helpers DSL)"]
    BlLLM --> Sandbox["AST Security Sandbox (ast_sandbox.py)"]
    Sandbox -->|"SandboxViolation"| BlFix["Fixer LLM (up to 3 attempts)"]
    Sandbox -->|"Passed"| BlRun["Headless Blender runner.py + scene_helpers + preview_render"]
    BlRun -->|"Traceback / Exit != 0"| BlFix
    BlFix --> Sandbox
    BlRun -->|"model.gltf + model.glb + views"| Post

    Post --> Val["Geometry Checks (pygltflib + trimesh) + Khronos glTF-Validator"]
    Val -->|"Profile Error"| FailFix["Retry Fixer or mark Failed"]
    Val -->|"Valid"| Store["AssetStorage (Supabase S3 / Local) + DB Save"]
```

### 2.2. Backend Benchmark Comparison (Measured in This Repo)

We benchmarked the exact same prompt (`medieval stone well with wooden bucket`) on both engines in this repository:

| Metric | `ScultaBackend` (`sculta 0.4.6` WASM) | `BlenderProceduralBackend` (`Blender 5.3.0`) |
|---|---|---|
| **Build + GLB + Preview Time** | **~0.47s** (geometry eval **25 ms**!) | **~6–7s** (excluding LLM call) |
| **Well Benchmark Stats** | `716` tris, `1056` verts, `12` materials, `42.8 KB` | `704` tris, `1614` verts, `8` materials |
| **CSG Quality (hollows, cutouts)** | Strict `--strict` manifold CSG; hollow well & bucket worked first try | Depends on `boolean_cut` and normals |
| **Automated Contact Critique** | Built-in `--critique` outputs JSON (`CONTACT` vs `INTERSECTING`) | Visual / VLM check only |
| **Execution Safety** | Sandboxed `sculta-pipe` DSL with zero OS/file access | Requires static `ast_sandbox.py` |
| **Textures & Organics** | Solid PBR materials (`color`, `metallic`, `roughness`); `TEXCOORD_0` only if `unwrap()` | Full `bmesh` organics (trees, rocks) + Cycles CPU texture baking to `textures/*.png` |
| **Native Export Formats** | Native `.glb` (unpacked to `.gltf + .bin` by `PostProcessor`) | Native `.gltf + .bin` and `.glb` |

### 2.3. `BackendRouter` Logic & ImGui Chat Selector

Inside the engine's ImGui chat, users see one clean 3-option dropdown (no low-level jargon):
1. **`Auto` *(default)*** — `BackendRouter` picks the optimal engine automatically:
   - If `generate_textures == True` → **`blender`** (only Blender bakes raster `textures/*.png`).
   - If the prompt contains organic/nature keywords (`tree`, `pine`, `oak`, `bush`, `grass`, `flower`, `rock`, `stone`, `cliff`, `crystal`, `mushroom`, `terrain`) → **`blender`**.
   - For architecture, furniture, vehicles, weapons, containers, and hard-surface props (`house`, `well`, `tower`, `bridge`, `crate`, `barrel`, `table`, `chair`, `sword`, `shield`, `chest`, `car`, `lantern`) → **`sculta`**.
   - Falls back to whichever binary is installed if the preferred engine is missing.
2. **`Fast / Structures` (`sculta`)** — forces Sculta (~0.5s: buildings, furniture, props, hard-surface).
3. **`Organic / Textures` (`blender`)** — forces Headless Blender (~7s: trees, rocks, baked PNG textures).

> [!IMPORTANT]
> **Single-Shot Unified Prompt, Asset Groups & Backend Pinning (`mode="auto"`):**
> To conserve free-tier LLM RPM quotas, **normal generation (`v0` / new asset) and same-backend `refine` execute in 1 single LLM call total** (not 3 separate Planner + Intent + Coder calls). The prompt accepts **any language** (e.g. Russian or English) and returns one unified response combining intent & asset-group resolution, compact blueprint planning, `detected_language` metadata, English `assistant_reply` / localized reply matching `detected_language`, and the target script (`script.sculta` or `script.py`):
> 1. **`refine`** (*"make the roof taller"*, *"go back to the house and add a chimney"*): loads `previous_script` from the target `asset_group_id`'s latest version (`vN`), isolates `chat_history` strictly to that `asset_group_id` (so earlier/other objects never leak into edits), sets `parent_version = vN`, and enforces **Backend Pinning** — if `vN` was built with `sculta`, `vN+1` stays on `sculta` because the Refiner edits `script.sculta`, not Python (and vice versa for `blender`). Executed in **1 LLM call**.
> 2. **`new_asset`** (*"looks great, now create a goat"*): assigns a fresh `asset_group_id`, resets `previous_script = None`, sets `parent_version = NULL`, **unlocks `BackendRouter`** (using `recommended_backend` / heuristics, so a goat routes to `blender` even though the house used `sculta`), preserves the session's `style_preset`, and keeps earlier asset groups intact in history and `/models`. If a follow-up triggers a cross-backend switch (e.g., `sculta` -> `blender`), it returns `{intent: "new_asset", english_prompt, recommended_backend: "blender", detected_language}` and triggers the target backend's single-shot Plan+Code call.
> 3. **`chat_only`** (*"awesome, thanks!"*, *"how many triangles does it have?"*): replies immediately in `detected_language` (`assistant_reply`) without invoking Sculta or Blender.
> - **Separate LLM calls run ONLY as post-checks / recovery:** `Fixer LLM` (only if build or deterministic geometry validation fails) and `VLM Visual Critic` (only when `quality="hero"` to inspect `preview.png`).

### 2.4. Asynchronous HTTP Cycle (`sequenceDiagram`)

```mermaid
sequenceDiagram
    actor User as User (in ImGui Chat)
    participant Engine as Nixie / Pixel Engine (C++ Thread)
    participant API as FastAPI (routes_sessions / routes_jobs)
    participant Orch as PipelineOrchestrator
    participant DB as Supabase Postgres (SessionStore)
    participant Backend as BackendRouter -> Sculta / Blender
    participant PostVal as PostProcessor + GeometryChecks + S3

    User->>Engine: Types "medieval stone well" (backend="auto")
    Engine->>API: POST /sessions (style_preset)
    API-->>Engine: 201 Created { session_id }

    Engine->>API: POST /sessions/{id}/messages (prompt, backend="auto")
    API->>Orch: JobManager.submit(...)
    API-->>Engine: 202 Accepted { job_id, status: "queued" }

    loop Poll every 500 ms (Render Loop stays non-blocked)
        Engine->>API: GET /jobs/{job_id}
        API-->>Engine: { status: "building", step_label: "...", progress: 0.55 }
    end

    Orch->>Backend: route(req) -> ScultaBackend (v1)
    Backend->>Backend: Coder LLM -> eval --strict --critique -> (AutoFix on error)
    Backend-->>Orch: raw model.glb + preview.png + script.sculta
    Orch->>PostVal: Unpack GLB->glTF+bin, ensure TEXCOORD_0, check min_y==0, upload S3
    PostVal-->>Orch: ValidationReport(passed=true) + HTTPS URLs
    Orch->>DB: save_next_version(v1, backend_used="sculta", script_code, urls)

    Engine->>API: GET /jobs/{job_id}
    API-->>Engine: { status: "done", version: 1, backend_used: "sculta", assets, stats }
    Engine->>Engine: Downloads & loads model.glb into Viewport

    User->>Engine: Types "Paint the roof green"
    Engine->>API: POST /sessions/{id}/messages (mode="auto")
    Orch->>DB: get_current_version() -> v1 (backend_used="sculta")
    Orch->>Backend: Pinned ScultaBackend (Refiner LLM + script v1)
    Backend-->>Orch: model.glb (v2)
    Orch->>DB: save_next_version(v2)

    User->>Engine: Clicks "Rollback to v1"
    Engine->>API: POST /sessions/{id}/rollback/1
    API->>DB: rollback(session_id, 1)
    API-->>Engine: { current_version: 1, glb_url, gltf_bundle_url }
```

### 2.5. Cloud Deployment Topology (`Cloud Backend`)

```mermaid
flowchart LR
    Engine["Nixie / Pixel Engine (C++17 + ImGui)"] -->|"HTTPS + X-API-Key"| Server["Hugging Face Spaces Gradio+FastAPI (2 vCPU, 16 GB RAM): API + /ui + Sculta + Blender"]
    Server -->|"SQL (psycopg)"| PG["Supabase PostgreSQL (500 MB)"]
    Server -->|"S3 API (boto3)"| S3["Supabase Storage S3 (1 GB)"]
    S3 -->|"HTTPS Download"| Engine
    Server -->|"HTTPS"| LLM["LiteLLM: Gemini 3.x/2.5 -> NVIDIA NIM Free"]
    Doppler["Doppler Cloud (dev / prod)"] -.->|"Env Secrets"| Server
```

*Engine benefit:* The C++ client never needs Python, Blender, Sculta, or LLM keys — it only sends HTTPS requests with `X-API-Key` and downloads `model.glb` (or `bundle.zip`) directly from `Supabase Storage`.

---

## 3. Module Dependency Graph & Layer Rules

To avoid circular imports (`ImportError`) when rebuilding from scratch, the codebase is strictly layered in **one direction** (upper layers may import lower layers, **never the reverse**):

```mermaid
flowchart LR
    L0["Layer 0: config.py, security/, validation/, storage/"] --> L1["Layer 1: llm/ (parsers, prompt_loader, client)"]
    L1 --> L2["Layer 2: backends/ (base, blender_procedural, sculta, router)"]
    L0 --> L2
    L2 --> L3["Layer 3: core/ (session_store, job_manager, orchestrator)"]
    L3 --> L4["Layer 4: api/ (schemas, routes_*, main.py) and cli/app.py"]
    Ext["External Process: blender_runtime/ (inside Blender Python)"] -.->|"Invoked via subprocess CLI"| L2
    L1 -.->|"Reads scene_helpers.py AST without importing bpy"| Ext
```

### Two Isolated Python Worlds (Critical to Understand)
1. **Outer Python (`.venv`, Python 3.11):**
   - Hosts `src/nixie_ai/*`, `scripts/*`, `tests/*`.
   - Has `fastapi`, `litellm`, `trimesh`, `pygltflib`, `pillow`, `typer`, `pydantic`, `psycopg`, `boto3`.
   - **Does NOT have `bpy` or `mathutils`.** Any `import bpy` inside `src/nixie_ai/` will fail.
   - Therefore, `prompt_loader.py` reads `blender_runtime/scene_helpers.py` as plain text via Python's built-in `ast` module to extract signatures and docstrings **without importing it**.
2. **Blender Embedded Python (`blender_runtime/`, Python 3.11 in Blender 4.2 LTS or 3.13 in Blender 5.3):**
   - Runs as an isolated subprocess: `blender --background --factory-startup --python blender_runtime/runner.py -- ...`.
   - Has `bpy`, `bmesh`, `mathutils`, **but does NOT have `Pillow`, `fastapi`, `litellm`, or `pydantic`**.
   - Therefore, `preview_render.py` renders 4 separate PNGs (`view_0.png .. view_3.png`) inside Blender, and outer Python stitches them into a `2x2` `preview.png` using `Pillow`.

---

## 4. Detailed File-by-File Breakdown

Below is every file in our clean v2 architecture (including modules we will write layer by layer starting in Sprint 1). For each file: **purpose**, **inputs/outputs**, **key symbols**, **connections**, and **pitfalls**.

---

### 4.1. Root & YAML Configuration (`pyproject.toml`, `configs/`, `.gitignore`)

#### [`pyproject.toml`](file:///c:/Users/user/Documents/GitHub/Nixie-AI/pyproject.toml)
- **Purpose:** Package manifest for `uv` and `hatchling`; declares dependencies, CLI entrypoint `nixie-ai = "nixie_ai.cli.app:app"`, `pytest` settings, and `ruff` lint rules.
- **Key details:**
  - `packages = ["src/nixie_ai"]` prevents accidental imports of uninstalled code.
  - `[tool.pytest.ini_options]`: `asyncio_mode = "auto"` and `asyncio_default_fixture_loop_scope = "function"`.
  - `[tool.ruff.lint]`: `E, F, I, UP, B` (style, errors, import sorting, Python 3.11+ modernization, bugbear).
- **Sprint 1 addition:** add `"psycopg[binary]>=3.2.0"` and `"boto3>=1.35.0"` for Supabase Postgres + S3 Storage.
- **Pitfall:** when editing `pyproject.toml` offline, run `uv sync --offline` to refresh `uv.lock` from the local cache.

#### [`.gitignore`](file:///c:/Users/user/Documents/GitHub/Nixie-AI/.gitignore)
- **Purpose:** Keeps `.venv/`, caches (`__pycache__/`, `.pytest_cache/`, `.ruff_cache/`), local `.env`, generated outputs (`GeneratedModels/`), and local SQLite files (`*.db`, `*.sqlite3`) out of Git.

#### [`configs/default.yaml`](file:///c:/Users/user/Documents/GitHub/Nixie-AI/configs/default.yaml)
- **Purpose:** Non-secret default runtime settings committed to Git:
  - `llm`: primary models (`model`, `fixer_model`, `planner_model`, `critic_model` = `gemini/gemini-3.8-flash`), `fallbacks` & `critic_fallbacks` (`Gemini 3.8→2.5` → `NVIDIA NIM Free`), `temperature`, `max_tokens`.
  - `sculta` / `blender`: binary paths (blank = auto-detect) and subprocess timeouts.
  - `validation`: `poly_budget` (`10000`), `min_bound_meters` (`0.05`), `max_bound_meters` (`100.0`), `ground_tolerance` (`0.02`).
  - `pipeline`: `default_backend: "auto"`, `max_retries: 3`, `default_style_preset: "low_poly_stylized"`.
  - `storage` & `server`: `backend`, `s3_bucket`, `s3_region`, `output_dir`, `db_path`, `host`, `port`, `require_api_key`.
- **Override order:** `configs/default.yaml` < Doppler / `.env` environment variables < explicit `Settings.load(...)` overrides in tests.

#### [`configs/styles.yaml`](file:///c:/Users/user/Documents/GitHub/Nixie-AI/configs/styles.yaml)
- **Purpose:** Presets for visual art direction (`low_poly_stylized`, `voxel_like`, `realistic_pbr`), specifying `description`, `poly_budget`, `bevel_width`, and `flat_shading`. `Orchestrator` and `PromptLoader` inject the chosen style's description and polygon budget into LLM prompts.

---

### 4.2. Prompts & Few-Shot Examples (`prompts/`)

- **`prompts/coder_system.md`, `refiner_system.md`, `fixer_system.md`:** System instructions for `BlenderProceduralBackend` (allowed imports, `sh.reset_scene()`, forbid `finalize_and_export()`, enforce `place_on_ground` / `place_on_top` / `attach_to_side`, plus `{{AUTO_GENERATED_API_DOCS}}` placeholder).
- **`prompts/sculta_coder_system.md`, `sculta_refiner_system.md`, `sculta_fixer_system.md`:** System instructions for `ScultaBackend` (inject `sculta spec` + `--scene` / `#` comment rules + alignment helpers `align_z0(0)` / `on(base)`).
- **`prompts/planner_system.md` & `prompts/critic_system.md`:** JSON blueprint architect & 4-view visual quality critic prompts (Phase 2).
- **`prompts/few_shot_examples/*.py` & `*.sculta`:** Verified reference assets (`01_wooden_house.py`, `02_pine_tree.py`, `01_medieval_well.sculta`, etc.) used in prompts and `MockLLMClient`.

---

### 4.3. Application Config (`src/nixie_ai/config.py`)

- **Purpose:** Single source of truth (`Settings(BaseSettings)` with `env_prefix="NIXIE_"`), merging `configs/default.yaml`, Doppler / `.env` via `load_dotenv(root / ".env", override=False)`, and binary auto-discovery (`discover_sculta_bin()`, `discover_blender_bin()`, `discover_gltf_validator_bin()`).
- **Important detail:** Always call `load_dotenv(..., override=False)` inside `Settings.load()`:
  - When launched via `doppler run -- ...`, Doppler injects secrets into `os.environ` first, and `override=False` ensures `.env` does not overwrite them.
  - Without Doppler, a local `.env` works seamlessly, and non-`NIXIE_` keys (`GEMINI_API_KEY`, `NVIDIA_NIM_API_KEY`, `DATABASE_URL`, `S3_*`) are exported to `os.environ` for `litellm`, `psycopg`, and `boto3`.

---

### 4.4. Security (`src/nixie_ai/security/ast_sandbox.py`)

- **Purpose:** Static AST gatekeeper protecting the host from unsafe LLM-generated Python before running Blender.
- **How it works:** `ast.parse()` + `ast.walk()` validates:
  - `ALLOWED_IMPORTS = {"math", "random", "scene_helpers", "bmesh", "mathutils"}` (blocks relative imports and OS/network packages).
  - `FORBIDDEN_CALLS` (`eval`, `exec`, `compile`, `open`, `__import__`, `getattr`, `setattr`, `delattr`, `globals`, `locals`, `vars`, `input`, `breakpoint`, and direct `finalize_and_export()`).
  - `FORBIDDEN_ATTRS` (`__subclasses__`, `__bases__`, `__mro__`, `__class__`, `__globals__`, `__builtins__`, `__code__`, `__closure__`, `__dict__`).
- **Output:** Raises `SandboxViolation(Exception)` with an actionable error message routed to `Fixer LLM`. *(Not needed for `ScultaBackend`, since `sculta-pipe` has no OS/file access.)*

---

### 4.5. Validation & Post-Processing (`src/nixie_ai/validation/`)

#### `geometry_checks.py`
- **Purpose:** Enforces the **Engine-Safe Profile** on exported assets before delivery.
- **Checks:**
  1. `_check_gltf_json(gltf_path)`: valid JSON, relative URIs only (`buffers[].uri`, `images[].uri` exist on disk, no `C:\`, `/`, `://`, `..`), `mode == 4` (`TRIANGLES`), required `POSITION`, `NORMAL`, `TEXCOORD_0`.
  2. `_check_glb_geometry(glb_path)`: loads via `trimesh.load(..., force="scene")`, checks finite coordinates/normals (no `NaN`/`Inf`), `min_triangles <= triangles <= poly_budget` (default `min_triangles = 12` to reject empty or single-cube degeneracy), floating-island detection (`trimesh.split()`), reasonable bounds (`min_bound_meters .. max_bound_meters`), and bottom-center ground pivot (`abs(min_y) <= ground_tolerance`).
- **Two-Tier Quality Gate:** Tier 1 deterministic Python geometry checks (~50 ms) validate exact structural/Engine-Safe rules, while Tier 2 `VLM Visual Critic` inspects the 4-view `preview.png` for semantic likeness and visual defects.
- **Returns:** `ValidationReport(passed, errors, warnings, stats)`.

#### `gltf_validator.py`
- **Purpose:** Optional wrapper around the external **Khronos `glTF-Validator`** CLI binary. Returns `KhronosReport(available=False, passed=True)` gracefully if the binary is not installed.

#### `postprocessor.py` *(v2)*
- **Purpose:** Unifies `ScultaBackend` and `BlenderProceduralBackend` outputs to the exact Engine-Safe specification:
  1. Loads `model.glb` via `pygltflib`.
  2. Generates and injects box-projected `TEXCOORD_0` (`VEC2 FLOAT`) into primitives that lack UVs (Sculta skips UVs unless `unwrap()` is called).
  3. Centers bottom-center pivot to `(0, 0, 0)` (`min_y == 0.0`, X/Z centered) if offset.
  4. Rewrites `model.glb` and unpacks `model.gltf` + `model.bin` (`uri: "model.bin"`), so both backends produce the exact same file layout.

---

### 4.6. LLM Layer (`src/nixie_ai/llm/`)

#### `parsers.py`
- Extracts fenced code blocks (`extract_code_block(text, langs=("sculta", "python"))`) and JSON objects (`extract_json_object(text)` for Planner & VLM Critic).

#### `prompt_loader.py`
- Parses `blender_runtime/scene_helpers.py` via `ast.parse()` (without importing `bpy`) to auto-generate `{{AUTO_GENERATED_API_DOCS}}`, caches `sculta spec` for `{{SCULTA_SPEC}}`, and loads few-shot examples from `prompts/few_shot_examples/`.

#### `client.py`
- `LLMClient(Protocol)`: `async def complete(messages, model=None, temperature=0.2, max_tokens=4096) -> str`.
- `LiteLLMClient`: sets `LITELLM_LOCAL_MODEL_COST_MAP=True` before importing `litellm`, filters fallback chains (`NIXIE_LLM_FALLBACKS` / `NIXIE_CRITIC_FALLBACKS`) to models whose provider API keys exist in `os.environ`, automatically fails over on `RateLimitError` / `429` in priority order (**Gemini 3.8 → 3.6 → 3.5 → 3.1-lite → Gemini 2.5 → NVIDIA NIM Free**), maintains a **60-second in-memory cooldown** (`rate_limit_cooldown_sec`) per rate-limited model so subsequent requests jump straight to a healthy model, and raises a structured `provider_rate_limited` error if all configured providers are exhausted.
- `MockLLMClient`: offline deterministic mock for `pytest` (matches keywords only after `TASK:` / `USER EDIT REQUEST:`, never inside `REFERENCE EXAMPLES:`).

---

### 4.7. Headless Blender Runtime (`blender_runtime/`)

> [!WARNING]
> Files inside `blender_runtime/` execute inside **Blender's embedded Python**, not `.venv`.

- **`scene_helpers.py`:** High-level DSL over `bmesh`/`bpy` (`MAX_VERTICES = 200_000`, `reset_scene()`, primitives `add_box`, `add_cylinder`, `add_hollow_cylinder`, `add_cone`, `add_sphere`, `add_gable_roof`, `add_hip_roof`, `add_stairs`, `add_arch`, `add_pipe_or_beam`, `add_lowpoly_foliage`, `add_lowpoly_rock`, world-bbox alignment `place_on_ground`, `place_on_top`, `attach_to_side`, `apply_bevel`, `boolean_cut`, `make_material`, `finalize_and_export()`).
- **`preview_render.py`:** Auto-frames camera around scene bounds and renders 4 views (`view_0.png .. view_3.png`) using `BLENDER_WORKBENCH` with `CYCLES` CPU fallback.
- **`runner.py`:** CLI entrypoint (`blender -b --factory-startup --python-exit-code 1 --python blender_runtime/runner.py -- --script ... --out ...`), runs user script via `runpy`, enforces `finalize_and_export()`, and calls `preview_render` non-fatally.

---

### 4.8. Backends & Router (`src/nixie_ai/backends/`)

- **`base.py`:** `Strategy` pattern interface (`GenerationRequest`, `GenerationArtifact`, `BaseGeneratorBackend`).
- **`sculta.py`:** Primary fast backend (~0.5s). Runs `sculta eval --scene --strict --critique --json --out model.glb --render .nixie/preview.png --size 1024 script.sculta` with a sanitized subprocess `env`, feeds syntax/manifold/critique errors back to `Fixer LLM` (up to `max_retries`), runs `postprocessor.py`, then `geometry_checks.py`.
- **`blender_procedural.py`:** Organic/textures backend (~7s). Runs AST Sandbox → Headless Blender subprocess (sanitized `env`) → Pillow 2×2 preview stitcher → `geometry_checks.py`, with `Fixer LLM` retry loop.
- **Subprocess Environment Isolation:** Both backends spawn child processes with a minimal sanitized `env` (`PATH`, `HOME`/`USERPROFILE`, `TEMP` only — stripping `GEMINI_API_KEY`, `NVIDIA_NIM_API_KEY`, `DATABASE_URL`, `S3_*`, `NIXIE_SERVER_API_KEY`) as defense-in-depth alongside `ast_sandbox.py` and prompt hardening.
- **`router.py`:** `BackendRouter` selecting `ScultaBackend` vs `BlenderProceduralBackend` for `backend="auto"|"sculta"|"blender"`.

---

### 4.9. Core Orchestration, DB & Cloud Storage (`src/nixie_ai/core/`, `src/nixie_ai/storage/`)

#### `core/session_store.py`
- Stores chat sessions, message history, and versioned scripts (`v1`, `v2`, ...) with `rollback`. Uses **Supabase PostgreSQL** (`DATABASE_URL` via `psycopg` + **`psycopg_pool`** connection pooling reusing 3–5 persistent connections to Supabase Transaction Pooler instead of reconnecting per request) in cloud/dev and automatic **SQLite** fallback when `DATABASE_URL` is unset (e.g., `pytest` in `tmp_path`).

```mermaid
erDiagram
    SESSIONS ||--o{ MESSAGES : has
    SESSIONS ||--o{ VERSIONS : tracks
    SESSIONS ||--o{ JOBS : runs
    SESSIONS {
        string session_id PK
        string client_id "From X-Client-ID header"
        string style_preset
        string output_root
        int current_version
        string created_at
        string updated_at
    }
    MESSAGES {
        int id PK
        string session_id FK
        string asset_group_id
        string role
        string content
        int version
        string created_at
    }
    VERSIONS {
        int id PK
        string session_id FK
        int version
        int parent_version "NULL for new_asset, vN for refine"
        string asset_group_id
        string asset_label
        string language "en | ru | ..."
        string backend_used "sculta | blender"
        string prompt
        string script_code
        string asset_dir
        string gltf_path
        string glb_path
        string preview_path
        string glb_url "HTTPS URL (Supabase S3 or /assets)"
        string gltf_bundle_url "HTTPS URL to zip (.gltf+.bin+textures)"
        string preview_url "HTTPS URL to preview.png"
        int triangles
        int vertices
        int materials
        string bounds_json
        float elapsed_sec
        string created_at
    }
    JOBS {
        string job_id PK
        string session_id FK
        string status "queued | building | done | failed"
        float progress
        int queue_position
        string intent "refine | new_asset | chat_only"
        string assistant_reply
        int version
        string backend_used
        string result_json
        string error_code
        string error_message
        string created_at
        string updated_at
    }
```

#### `storage/` (`base.py`, `s3_storage.py`, `local_storage.py`)
- **`LocalAssetStorage`:** keeps files in `GeneratedModels/` and serves them via `GET /assets/{asset_id}/{filename}` for local testing.
- **`S3AssetStorage`:** packages `model.gltf` + `model.bin` + `textures/` into `bundle.zip`, uploads `model.glb`, `bundle.zip`, and `preview.png` to **Supabase Storage** (`boto3` using `S3_ENDPOINT_URL`, `S3_REGION`, `S3_BUCKET`), and returns public HTTPS URLs (`S3_PUBLIC_BASE_URL/...`). Implements **S3 Storage Hygiene** & **Ephemeral Disk Cleanup**: uploads only validated final versions (never failed retry attempts or `.nixie/` temp files), compresses `preview.png` (`<= 250 KB`), provides `delete_prefix()` for `DELETE /sessions/{id}`, and when `NIXIE_STORAGE_BACKEND=s3`, builds inside `tempfile.TemporaryDirectory()` which is deleted immediately after `publish()` so container disk never fills up.

#### `core/job_manager.py` & `core/orchestrator.py`
- **`JobManager`:** **in-memory RAM cache over the DB `jobs` table** + `asyncio.create_task` + per-backend `asyncio.Semaphore` concurrency limits (`max_concurrent_sculta`, `max_concurrent_blender`) reporting `queue_position` + **per-session `asyncio.Lock`** (prevents double-click race conditions on `UNIQUE(session_id, version)`). `GET /jobs/{job_id}` reads from RAM in `~0.1 ms` with zero Postgres load during 500 ms polling; DB is written only on state transitions and read on cache miss after restarts (interrupted `building`/`queued` jobs are marked `failed ("server restarted")` on boot).
- **`PipelineOrchestrator`:** validates session, runs the **Single-Shot Unified Plan+Code** flow (1 LLM call for normal generation or same-backend `refine`; separate post-check calls only for `Fixer` on errors or `VLM Critic` on `quality="hero"`), classifies multilingual follow-ups (`refine` | `new_asset` | `chat_only`, returning `english_prompt`, `recommended_backend`, `target_asset_group_id`, `detected_language`, `assistant_reply`), isolates `chat_history` by `asset_group_id`, enforces Backend Pinning on `refine` (or assigns a new `asset_group_id` + resets `previous_script` + unlocks `BackendRouter` on `new_asset`), invokes `AssetStorage.publish()`, saves version with `parent_version` and `language` to DB, and updates `jobs`.

---

### 4.10. HTTP API (`src/nixie_ai/api/`, `src/nixie_ai/main.py`)

- **`api/schemas.py`:** Pydantic v2 DTOs (`HealthResponse`, `CreateSessionRequest`, `SessionResponse`, `SendMessageRequest`, `JobAcceptedResponse`, `JobStatusResponse`, `SessionHistoryResponse`, `RollbackResponse`, `ModelsListResponse`).
- **Routes:** `routes_health.py` (`GET /health` public, executes a lightweight `SELECT 1` DB check — also used by free UptimeRobot/cron keep-alive pings), `routes_sessions.py` (`POST /sessions`, `DELETE /sessions/{id}`, `POST /sessions/{id}/messages`, `GET /sessions/{id}/history`, `POST /sessions/{id}/rollback/{ver}`), `routes_jobs.py` (`GET /jobs/{job_id}`), `routes_models.py` (`GET /models`, `GET /assets/{asset_id}/{filename}`). Protected by `X-API-Key` dependency when `NIXIE_SERVER_API_KEY` is non-empty, **`X-Client-ID` scoping** (`GET /models` and `DELETE /sessions/{id}` operate strictly on the caller's own `client_id` sessions), and **per-client / per-IP rate limiting** (`max_requests_per_min`, default `10`) so one user cannot exhaust free LLM quotas for other users.
- **`main.py`:** `create_app(settings=None, llm_client=None)` factory for clean `pytest` dependency injection + `lifespan` job shutdown.

---

### 4.11. CLI, Scripts & Deployment (`src/nixie_ai/cli/`, `scripts/`, `app.py`)

- **`src/nixie_ai/cli/app.py`:** Typer + Rich CLI (`doctor`, `run-script`, `gen --backend auto|sculta|blender`, `serve`, and later `batch`). Uses `Annotated[..., typer.Option(...)]` for `ruff` `B008` compliance.
- **`scripts/smoke_test_blender.py` / `smoke_test_sculta.py`:** Direct end-to-end verification without LLM calls.
- **`app.py`, `packages.txt`, `requirements.txt` (HF Spaces) & optional `Dockerfile`:** `app.py` mounts a lightweight Gradio test UI onto our FastAPI server via `gr.mount_gradio_app(fastapi_app, demo, path="/ui")` on port `7860`; `packages.txt` installs system packages (`nodejs`, `npm`, `blender` / graphics libs) on Hugging Face Spaces `CPU Basic`. Optional `Dockerfile` remains available for self-hosted/local containers.

---

### 4.12. Automated Tests (`tests/`)

| Test File | Scope | External Tools |
|---|---|---|
| `tests/test_ast_sandbox.py` | Valid `scene_helpers` scripts vs blocked OS/file/dunder exploits | None (~0.1s) |
| `tests/test_validation.py` | `geometry_checks.py` and `postprocessor.py` (`TEXCOORD_0`, `min_y`, `.glb` unpack) | None |
| `tests/test_prompt_loader.py` | AST docs from `scene_helpers.py`, `sculta spec`, code/JSON parsers | None |
| `tests/test_sculta_export.py` | End-to-end `ScultaBackend` with `MockLLMClient` + real `sculta` CLI | `sculta` (~0.5s) |
| `tests/test_blender_export.py` | End-to-end `BlenderProceduralBackend` with `MockLLMClient` + Headless Blender | `blender` (~4s) |
| `tests/test_api_flow.py` | Full HTTP flow via `httpx.ASGITransport` (`/health` → `v1` → `refine v2` → `rollback/1` → `/models`) | `sculta`/`blender` + SQLite |

---

## 5. Step-by-Step Build Guide: Writing the Project from Scratch Layer by Layer

To truly understand every single line of code, do NOT copy files randomly. Build **bottom-up layer by layer**, running the verification command after each layer:

### Layer 0: Manifest, Configs, and `Settings`
- **Files:** `pyproject.toml`, `.gitignore`, `configs/default.yaml`, `configs/styles.yaml`, `src/nixie_ai/__init__.py`, `src/nixie_ai/config.py`.
- **Key concepts:** how `load_dotenv(override=False)` + `yaml.safe_load()` + `pydantic-settings` combine in `Settings.load()`, why Doppler variables take precedence without overriding tests, and how binary discovery locates `sculta` and `blender`.
- **Verify:** `uv sync` and `doppler run -- uv run python -c "from nixie_ai.config import Settings; s=Settings.load(); print(s.resolved_sculta_bin, s.resolved_blender_bin)"`.

### Layer 1: Security (`ast_sandbox.py`), Validation (`geometry_checks.py`, `gltf_validator.py`), and `PostProcessor`
- **Files:** `src/nixie_ai/security/ast_sandbox.py`, `src/nixie_ai/validation/geometry_checks.py`, `gltf_validator.py`, `postprocessor.py`.
- **Key concepts:** how `ast.walk()` blocks unsafe Python before Blender launches, how `.gltf + .bin` differs from `.glb` (JSON + `BufferView` + `Accessor`), why `TRIANGLES` (`mode=4`) and `TEXCOORD_0` matter for C++, and how `pygltflib` unpacks `.glb` into `.gltf + .bin`.
- **Verify:** `uv run pytest tests/test_ast_sandbox.py tests/test_validation.py -v`.

### Layer 2: External 3D Runtime (`blender_runtime/`)
- **Files:** `blender_runtime/__init__.py`, `scene_helpers.py`, `preview_render.py`, `runner.py`.
- **Key concepts:** how `bmesh` builds primitives without `bpy.ops`, how `get_world_bbox()` computes world bounds after `view_layer.update()`, how `finalize_and_export()` bakes `matrix_world` into vertices and sets bottom-center pivot `(0, 0, 0)`, and how `preview_render.py` captures 4 views via `BLENDER_WORKBENCH`.
- **Verify:**
  ```powershell
  blender --background --factory-startup --python-exit-code 1 --python blender_runtime/runner.py -- --script prompts/few_shot_examples/01_wooden_house.py --out GeneratedModels/layer2_check
  ```

### Layer 3: Prompts & LLM Wrapper (`prompts/` + `src/nixie_ai/llm/`)
- **Files:** `prompts/*.md`, `prompts/few_shot_examples/*`, `src/nixie_ai/llm/parsers.py`, `prompt_loader.py`, `client.py`.
- **Key concepts:** how `prompt_loader` inspects `scene_helpers.py` via `ast` without importing `bpy`, how fenced code/JSON blocks are extracted, and how `LiteLLMClient` executes automatic rate-limit failover across `NIXIE_LLM_FALLBACKS` (`Gemini 3.8→2.5` → `NVIDIA NIM`).
- **Verify:** `uv run pytest tests/test_prompt_loader.py -v`.

### Layer 4: Generation Backends & Router (`src/nixie_ai/backends/`)
- **Files:** `base.py`, `sculta.py`, `blender_procedural.py`, `router.py`.
- **Key concepts:** the `Strategy` pattern (`BaseGeneratorBackend`), the self-healing loop `Coder → Execute → Validate → Fixer (max 3 retries)`, `sculta eval --scene --strict --critique --json`, and `BackendRouter`.
- **Verify:** `uv run pytest tests/test_sculta_export.py tests/test_blender_export.py -v`.

### Layer 5: DB Persistence, Cloud Storage, Jobs & Orchestrator (`src/nixie_ai/core/`, `storage/`)
- **Files:** `storage/base.py`, `local_storage.py`, `s3_storage.py`, `core/session_store.py`, `job_manager.py`, `orchestrator.py`.
- **Key concepts:** non-blocking `JobManager` (`asyncio.create_task`), Postgres + SQLite fallback in `SessionStore`, `S3AssetStorage` uploading `model.glb` / `bundle.zip` / `preview.png` to Supabase Storage, `rollback(version)`, and **Backend Pinning**.
- **Verify:** unit tests for `SessionStore` and `LocalAssetStorage`/`S3AssetStorage`.

### Layer 6: HTTP API, CLI & HF Spaces Deploy (`src/nixie_ai/api/`, `main.py`, `cli/app.py`, `app.py`)
- **Files:** `schemas.py`, `routes_*.py`, `main.py`, `cli/app.py`, `app.py`, `packages.txt`, `requirements.txt`, optional `Dockerfile`.
- **Key concepts:** `create_app(settings, llm_client)` factory for clean testing, `X-API-Key` header verification, `httpx.ASGITransport` integration tests, Typer CLI (`doctor`, `run-script`, `gen`, `serve`), and Hugging Face Spaces (`Gradio` + `gr.mount_gradio_app` on port `7860`).
- **Verify:** `uv run pytest -v`, `doppler run -- uv run nixie-ai doctor`, and `http://127.0.0.1:8000/docs`.

### Layer 7: Phase 2 (Quality Upgrade & Batch Mode)
- **Files layered on top of the stable core:** `Planner LLM` (JSON blueprint before `Coder`), `VLM Visual Critic` (inspecting `preview.png`), `blender_runtime/procedural_materials.py` (CPU baking to `textures/*.png`), `src/nixie_ai/cli/batch_runner.py` + `gallery_builder.py`.

---

## 6. Team Task Split (Lead vs Teymur) & Living Task Tracker

### 6.1. Zero-Conflict Collaboration Protocol

1. **Day 0 Contract Freeze (done first by Lead or together):**
   - Lock the boundary interfaces: `config.py`, `backends/base.py`, `validation/geometry_checks.py`, `llm/client.py`, `api/schemas.py`.
   - As long as interfaces remain stable, both engineers work in separate folders with almost zero merge conflicts.
2. **Module Ownership:**
   - Never silently modify another owner's contract file; coordinate any new field via a quick PR.
3. **Boundary Mocking:**
   - Teymur can develop and test `ast_sandbox`, `geometry_checks`, `scene_helpers`, `PromptLoader`, and `VLM Critic` independently of FastAPI or Supabase.
   - Lead can develop and test `ScultaBackend`, `PostProcessor`, `Orchestrator`, `SessionStore`, and FastAPI using `MockLLMClient` before Teymur's prompts are finalized.

### 6.2. Module Ownership Matrix

| Module / Directory | Owner | Scope |
|---|---|---|
| `config.py`, `backends/base.py`, `backends/router.py` | **Lead** | Configuration, contracts, `auto\|sculta\|blender` routing |
| `backends/sculta.py`, `validation/postprocessor.py` | **Lead** | Sculta integration, `.glb` → `.gltf+.bin` unpack, auto-UV `TEXCOORD_0` |
| `core/` (`session_store`, `job_manager`, `orchestrator`) + `storage/` | **Lead** | Supabase Postgres / SQLite, `S3AssetStorage`, job queue, orchestration |
| `api/` (`schemas`, `routes_*`, `main.py`, `X-API-Key`) + `app.py` | **Lead** | Engine HTTP API contract, HF Spaces Gradio+FastAPI deploy, e2e tests |
| `security/ast_sandbox.py` + `test_ast_sandbox.py` | **Teymur** | AST sandbox & security unit tests |
| `validation/geometry_checks.py`, `gltf_validator.py` | **Teymur** | Engine-Safe Profile checks, Khronos validator wrapper, unit tests |
| `llm/` (`parsers.py`, `prompt_loader.py`, `critic.py`) + `prompts/` | **Teymur** | Prompts (Blender + Sculta + Planner + Critic), few-shot examples, parsers |
| `blender_runtime/` (`scene_helpers`, `preview_render`, `procedural_materials`) | **Teymur** | DSL primitives, `align_xy` fix, `textures/*.png` baking, Blender tests |
| `cli/` (`app.py`, `batch_runner.py`, `gallery_builder.py`) | **Shared / Teymur** | CLI commands, parallel batch runner, HTML asset gallery |

---

### 6.3. Teymur's Task Backlog (`TEYMUR-01` .. `TEYMUR-08`)

> [!TIP]
> **We track all team tasks directly here using Markdown checkboxes (`[ ]` / `[x]`).** Mark `[x]` once the PR is merged into `main`.

- [ ] **`TEYMUR-01` [P0 · Sprint 1] — AST Security Sandbox (`security/ast_sandbox.py`)**
  - **Goal:** Build the static AST analyzer for LLM-generated Blender scripts to block OS, file system, and Python introspection escapes.
  - **Files:** `src/nixie_ai/security/ast_sandbox.py`, `tests/test_ast_sandbox.py`.
  - **Contract:** `class SandboxViolation(Exception)` and `def validate_generated_script(source_code: str) -> None`.
  - **DoD:** allow only `math`, `random`, `scene_helpers`, `bmesh`, `mathutils`; block `os`, `sys`, `subprocess`, relative imports, `eval`/`exec`/`open`/`__import__`/`getattr`, dunder attributes, and direct `finalize_and_export()` calls; ≥12 passing tests. (~2–3h)

- [ ] **`TEYMUR-02` [P0 · Sprint 1] — Geometry Validator & Khronos Wrapper (`validation/`)**
  - **Goal:** Enforce Engine-Safe Profile rules across `.gltf`, `.bin`, and `.glb` outputs.
  - **Files:** `src/nixie_ai/validation/geometry_checks.py`, `src/nixie_ai/validation/gltf_validator.py`, `tests/test_validation.py`.
  - **Contract:** `ValidationReport`, `validate_asset_outputs(...)`, `run_gltf_validator(...)`.
  - **DoD:** verify relative URIs, missing `.bin`/`textures/*.png`, `mode == 4` (`TRIANGLES`), `POSITION`/`NORMAL`/`TEXCOORD_0`, finite coords/normals, `min_triangles >= 12`, `poly_budget`, floating-island detection (`trimesh.split()`), `abs(min_y) <= ground_tolerance`; gracefully skip missing `gltf_validator`; unit tests for failure cases. (~3–4h)

- [ ] **`TEYMUR-03` [P0 · Sprint 1] — Parsers, Prompt Loader & DSL Auto-Docs (`llm/`)**
  - **Goal:** Parse code/JSON blocks from LLM replies and auto-generate `scene_helpers.py` API docs via `ast` without importing `bpy`.
  - **Files:** `src/nixie_ai/llm/parsers.py`, `src/nixie_ai/llm/prompt_loader.py`, `tests/test_prompt_loader.py`.
  - **DoD:** `extract_code_block(text, langs=("python", "sculta"))`, `extract_json_object(text)`, `{{AUTO_GENERATED_API_DOCS}}` and `{{SCULTA_SPEC}}` injection, all tests passing. (~2–3h)

- [ ] **`TEYMUR-04` [P0 · Sprint 1] — `blender_runtime/scene_helpers.py` & Alignment Fixes**
  - **Goal:** Implement `scene_helpers.py`, `preview_render.py`, `runner.py`, fixing the 4 LLM pitfalls discovered in our well test (see Section 7).
  - **Files:** `blender_runtime/scene_helpers.py`, `blender_runtime/preview_render.py`, `blender_runtime/runner.py`, `tests/test_blender_export.py`.
  - **DoD:** smart `align_xy=None` in `place_on_top()`, dedicated `add_hollow_cylinder()` helper, mandatory `view_layer.update()` before baking `matrix_world`, and `test_blender_export.py` passing with `min_y == 0.0` + `preview.png`. (~4–5h)

- [ ] **`TEYMUR-05` [P1 · Sprint 2] — Prompt Library & Few-Shot Examples (Sculta + Blender)**
  - **Goal:** Curate 4–5 reference examples per backend and tune system prompts for high first-pass success.
  - **Files:** `prompts/coder_system.md`, `refiner_system.md`, `fixer_system.md`, `sculta_coder_system.md`, `sculta_refiner_system.md`, `sculta_fixer_system.md`, `prompts/few_shot_examples/*.py`, `*.sculta`.
  - **DoD:** ≥80% pass rate within 1–3 attempts on a 10-prompt benchmark (5 Sculta + 5 Blender). (~4–6h)

- [ ] **`TEYMUR-06` [P1 · Sprint 2] — `VLM Visual Critic` on 4-View `preview.png`**
  - **Goal:** Enable multimodal inspection of `preview.png` using the `NIXIE_CRITIC_FALLBACKS` chain.
  - **Files:** `prompts/critic_system.md`, `src/nixie_ai/llm/critic.py`, integration into `ScultaBackend` / `BlenderProceduralBackend` when `quality="hero"`.
  - **DoD:** base64 image support in `LLMClient`, JSON `{"passed": bool, "score": int, "issues": [...], "fix_instructions": str}`, 1–2 automated `Refiner LLM` passes when `score < 8`. (~4–5h)

- [ ] **`TEYMUR-07` [P2 · Sprint 3] — Procedural Blender Materials & `textures/*.png` Baking**
  - **Goal:** Implement Level 2 textures for `--textures` mode.
  - **Files:** `blender_runtime/procedural_materials.py`, updates to `make_material()` and `finalize_and_export()` in `scene_helpers.py`.
  - **DoD:** ≥5 presets (`wood_planks`, `brick_wall`, `cobblestone`, `roof_tiles`, `grass_ground`), CPU Cycles diffuse baking to `textures/*.png`, valid relative URIs in `model.gltf`. (~5–6h)

- [ ] **`TEYMUR-08` [P2 · Sprint 3] — Parallel `nixie-ai batch` & HTML Gallery (`gallery_builder.py`)**
  - **Goal:** Build high-throughput batch generation and visual triage gallery.
  - **Files:** `src/nixie_ai/cli/batch_runner.py`, `src/nixie_ai/cli/gallery_builder.py`, `scripts/batch_prompts_starter.txt`, `batch` command in `cli/app.py`.
  - **DoD:** `--workers`, `--backend`, `--variations N`, `--max-cost-usd`, resume support, and `GeneratedModels/gallery.html` with filtering. (~4–5h)

---

### 6.4. Lead AI Engineer's Task Backlog (`LEAD-01` .. `LEAD-07`)

- [ ] **`LEAD-01` [P0 · Sprint 1] — Core Contracts, Supabase Deps & `LiteLLMClient` Failover**
  - **Files:** `pyproject.toml` (add `psycopg[binary]`, `psycopg-pool`, `boto3`), `src/nixie_ai/config.py`, `backends/base.py`, `api/schemas.py`, `llm/client.py` (skip fallback models lacking an API key, fail over across `NIXIE_LLM_FALLBACKS` / `NIXIE_CRITIC_FALLBACKS` on `429`, 60s `429` cooldown cache + `provider_rate_limited` error).
- [ ] **`LEAD-02` [P0 · Sprint 1] — Engine-Safe `PostProcessor`**
  - **Files:** `src/nixie_ai/validation/postprocessor.py`, `tests/test_postprocessor.py` (unpack `model.glb` → `model.gltf + model.bin`, inject box-UV `TEXCOORD_0`, center bottom pivot `min_y == 0`, package `bundle.zip`).
- [ ] **`LEAD-03` [P0 · Sprint 1] — `ScultaBackend` Implementation**
  - **Files:** `src/nixie_ai/backends/sculta.py`, `tests/test_sculta_export.py` (`sculta eval --scene --strict --critique --json` + Fixer loop on JSON errors and `PART_INTERSECTION`).
- [ ] **`LEAD-04` [P0 · Sprint 1] — `BackendRouter`, `SessionStore` (`psycopg_pool` + SQLite), `S3AssetStorage` & `Orchestrator`**
  - **Files:** `src/nixie_ai/backends/router.py`, `src/nixie_ai/storage/*`, `src/nixie_ai/core/*` (`psycopg_pool` connection pool, RAM cache over `jobs` table + `asyncio.Semaphore` concurrency limits + `queue_position`, per-session `asyncio.Lock`, `TemporaryDirectory` cleanup in S3 mode, `client_id` scoping, Single-Shot Unified Plan+Code flow, `asset_group_id` history isolation + `parent_version` lineage, Backend Pinning on `refine`, sanitized subprocess `env`, S3 hygiene + `delete_prefix()`).
- [ ] **`LEAD-05` [P0 · Sprint 2] — Cloud FastAPI Server with `X-API-Key`, `X-Client-ID` & Rate Limiting**
  - **Files:** `src/nixie_ai/api/*`, `src/nixie_ai/main.py`, `tests/test_api_flow.py` (`/health` with `SELECT 1`, `POST/DELETE /sessions`, `/messages`, `/jobs/{id}`, `/rollback/{ver}`, `/models`, `/assets/{id}/{file}`, `X-Client-ID` scoping, `max_requests_per_min` limiter).
- [ ] **`LEAD-06` [P1 · Sprint 2] — Typer CLI (`--backend`, `doctor`, `serve`) & Single-Shot Blueprint Parser**
  - **Files:** `src/nixie_ai/cli/app.py`, `src/nixie_ai/llm/blueprint.py` (embedded blueprint + code in 1 LLM call, saving RPM quota with no extra Planner round-trip).
- [ ] **`LEAD-07` [P1 · Sprint 2] — Hugging Face Spaces Deployment (`Gradio` + Mounted FastAPI)**
  - **Files:** `app.py` (`gr.mount_gradio_app` exposing FastAPI REST API + `/ui` test panel on port `7860`), `packages.txt`, `requirements.txt`, optional `Dockerfile` for local containers, Doppler `prod` config sync, deploy to Hugging Face Spaces, configure free uptime monitor (UptimeRobot / GitHub Actions cron every 3 days) targeting `/health` to prevent Supabase 7-day auto-pause and reduce HF Space cold starts, share OpenAPI URL + `X-API-Key` with engine dev.

---

### 6.5. Parallel Sprint Schedule

- **Sprint 1 — Core, DB, Storage & Both Backends (2–3 days):**
  - **Lead:** `LEAD-01` → `LEAD-02` → `LEAD-03` → `LEAD-04`.
  - **Teymur:** `TEYMUR-01` → `TEYMUR-02` → `TEYMUR-03` → `TEYMUR-04`.
- **Sprint 2 — Cloud FastAPI, HF Spaces Deploy, Prompts & VLM Critic (2–3 days):**
  - **Lead:** `LEAD-05` → `LEAD-06` → `LEAD-07`.
  - **Teymur:** `TEYMUR-05` → `TEYMUR-06`.
- **Sprint 3 — Textures & Batch Pipeline (2–3 days):**
  - **Teymur:** `TEYMUR-07` + `TEYMUR-08`.
  - **Lead:** PR reviews, 50-prompt benchmark stabilization, and final C++ engine integration.

### 6.6. Team Git Workflow & PR Checklist

1. Never push large features straight to `main` — use feature branches (`feat/teymur-ast-sandbox`, `feat/lead-sculta-backend`).
2. Before opening a PR, run locally:
   ```powershell
   uv run ruff check src tests blender_runtime scripts
   doppler run -- uv run pytest -v
   ```
3. **Never commit:** `.env`, `*.db`, `GeneratedModels/`, or temporary screenshots.
4. Any signature change in `scene_helpers.py` must pass `test_prompt_loader.py` so prompt API docs stay synced.

---

## 7. Lessons Learned Registry (Real Pitfalls Caught in Prototype)

Keep this checklist in mind while rewriting from scratch — every item below was a real bug hit in this repo:

1. **Stale `matrix_world` before baking transforms (`scene_helpers.py`):**
   - *Bug:* Blender exported `min_y = 0.5250 m` instead of `0.0` because `bpy.context.view_layer.update()` was not called after setting `location`.
   - *Fix:* Always call `bpy.context.view_layer.update()` before `obj.data.transform(obj.matrix_world)` and call `obj.data.update()` after shifting the pivot.
2. **`align_xy=True` trap in `place_on_top()` (`well_001`):**
   - *Bug:* The LLM placed left/right well posts at `(-0.85, 0)` and `(0.85, 0)` then called `place_on_top(post, platform)`, collapsing both posts onto center `(0, 0)`.
   - *Fix:* Default to `align_xy=None` (only center XY when `obj.location.x == 0 and obj.location.y == 0`) or document `align_xy=False` explicitly.
3. **Provider keys in `.env` invisible to `litellm` without `load_dotenv()` (`config.py`):**
   - *Bug:* `pydantic-settings` with `env_prefix="NIXIE_"` ignores `GEMINI_API_KEY` / `NVIDIA_NIM_API_KEY` and does not put them into `os.environ`.
   - *Fix:* Call `load_dotenv(root / ".env", override=False)` inside `Settings.load()` (preserving Doppler env vars when present).
4. **`litellm` startup offline hang (`client.py`):**
   - *Bug:* Importing `litellm` attempts to fetch a remote model cost map JSON from GitHub.
   - *Fix:* Set `os.environ.setdefault("LITELLM_LOCAL_MODEL_COST_MAP", "True")` before importing `litellm`.
5. **`MockLLMClient` matching words inside few-shot examples (`client.py`):**
   - *Bug:* Checking for `"pine"`/`"tree"` across the full prompt matched text inside `REFERENCE EXAMPLES:`.
   - *Fix:* Parse keywords only in the tail after `TASK:` or `USER EDIT REQUEST:`.
6. **Blender 5.3 `Material.use_nodes` deprecation:**
   - *Bug:* `mat.use_nodes = True` triggers a `DeprecationWarning` in Blender 5.3 because `node_tree` is created automatically.
   - *Fix:* Guard with `if mat.node_tree is None: mat.use_nodes = True`.
7. **No `Pillow` inside Blender Python:**
   - *Fact:* Blender's embedded Python lacks `PIL`. Render 4 individual PNGs inside Blender and stitch the `2x2` grid in outer Python via `Pillow`.
8. **`Sculta 0.4.6` quirks (`well_sculta`):**
   - *Comments:* Sculta-Pipe uses `#` for comments; `//` triggers a parse error.
   - *Multi-part export:* `--scene` is mandatory on `sculta eval`, otherwise only the last modified part is exported.
   - *UVs & `.gltf`:* Without `unwrap()`, Sculta omits `TEXCOORD_0` and exports only `.glb`. `PostProcessor` (`LEAD-02`) fixes both automatically.
9. **Windows `asyncio` in network-restricted sandboxes:**
   - Python's Windows `asyncio` event loop creates an internal loopback `socketpair()`, which can hang inside strict network-blocked sandboxes (runs instantly in normal terminals).
10. **Offline `uv sync` after editing `pyproject.toml`:**
    - Use `uv sync --offline` to refresh `uv.lock` from the local package cache when working without PyPI access.

---

## 8. Frozen v2 Reference Contracts

These exact interfaces are locked before Sprint 1 so Lead and Teymur integrate cleanly without touching each other's files.

### 8.1. Generator Backend Contract (`src/nixie_ai/backends/base.py`)

```python
from abc import ABC, abstractmethod
from collections.abc import Awaitable, Callable
from pathlib import Path
from typing import Literal
from pydantic import BaseModel

ProgressCallback = Callable[[str, str, float, int], Awaitable[None] | None]

class GenerationRequest(BaseModel):
    prompt: str
    session_id: str = "cli"
    backend: Literal["auto", "sculta", "blender"] = "auto"
    style_preset: str = "low_poly_stylized"
    poly_budget: int = 10000
    generate_textures: bool = False
    merge_meshes: bool = False
    previous_script: str | None = None
    previous_blueprint: dict | None = None
    chat_history: list[dict[str, str]] = []

class GenerationArtifact(BaseModel):
    asset_dir: Path
    gltf_path: Path
    glb_path: Path
    preview_path: Path | None = None
    backend_used: str  # "sculta" | "blender"
    script_used: str | None = None
    blueprint_used: dict | None = None
    triangle_count: int
    vertex_count: int
    material_count: int
    bounds_meters: list[float] = []
    elapsed_sec: float = 0.0
    attempts: int = 1
    assistant_message: str

class BaseGeneratorBackend(ABC):
    name: str

    @abstractmethod
    async def generate(
        self,
        req: GenerationRequest,
        work_dir: Path,
        on_progress: ProgressCallback | None = None,
    ) -> GenerationArtifact:
        """Produce valid model.gltf (+ model.bin / textures/) and model.glb inside work_dir."""
        ...
```

### 8.2. LLM Client, Providers & AST Sandbox (`llm/client.py`, `security/ast_sandbox.py`)

```python
# src/nixie_ai/llm/client.py
from typing import Protocol

class LLMClient(Protocol):
    async def complete(
        self,
        messages: list[dict[str, str]],
        model: str | None = None,
        temperature: float = 0.2,
        max_tokens: int = 4096,
    ) -> str: ...
```

**Supported Providers & Failover Order in `LiteLLMClient` (see [`configs/default.yaml`](file:///c:/Users/user/Documents/GitHub/Nixie-AI/configs/default.yaml)):**

| Tier / Provider | `NIXIE_LLM_MODEL` Format | Env API Key | Verified Model IDs |
|---|---|---|---|
| **Tier 1: Gemini 3.x** *(primary)* | `gemini/<model>` | `GEMINI_API_KEY` | `gemini/gemini-3.8-flash`, `gemini/gemini-3.6-flash`, `gemini/gemini-3.5-flash`, `gemini/gemini-3.1-flash-lite` |
| **Tier 2: Gemini 2.5** | `gemini/<model>` | `GEMINI_API_KEY` | `gemini/gemini-2.5-flash`, `gemini/gemini-2.5-flash-lite` |
| **Tier 3: NVIDIA Models (NIM Free)** | `nvidia_nim/<org>/<model>` | `NVIDIA_NIM_API_KEY` | `nvidia_nim/moonshotai/kimi-k3.1-pro`, `nvidia_nim/minimaxai/minimax-m3.1-flash`, `nvidia_nim/nvidia/nemotron-3-ultra-550b-a55b`, VLMs: `nvidia_nim/nvidia/nemotron-3.5-super-vl-120b-a12b`, `nvidia_nim/thinkingmachines/inkling-2-mini` |
| **Offline Tests** | `mock` | *(none)* | `mock` |

*Automatic rate-limit failover:* `LiteLLMClient` reads `NIXIE_LLM_FALLBACKS` (for Coder/Fixer/Planner) and `NIXIE_CRITIC_FALLBACKS` (for multimodal VLM Critic), skips models whose provider API key is missing/empty in `os.environ`, and automatically steps down the chain on `429 RateLimit` or quota errors.

```python
# src/nixie_ai/security/ast_sandbox.py
ALLOWED_IMPORTS = {"math", "random", "scene_helpers", "bmesh", "mathutils"}

class SandboxViolation(Exception):
    pass

def validate_generated_script(source_code: str) -> None:
    """Raise SandboxViolation on forbidden imports, calls, or dunder attributes."""
    ...
```

### 8.3. Validation & Post-Processor Contracts (`validation/`)

```python
# src/nixie_ai/validation/geometry_checks.py
from pathlib import Path
from typing import Any
from pydantic import BaseModel, Field

class ValidationReport(BaseModel):
    passed: bool
    errors: list[str] = Field(default_factory=list)
    warnings: list[str] = Field(default_factory=list)
    stats: dict[str, Any] = Field(default_factory=dict)

def validate_asset_outputs(
    asset_dir: Path,
    asset_name: str = "model",
    poly_budget: int = 10000,
    min_bound_meters: float = 0.05,
    max_bound_meters: float = 100.0,
    ground_tolerance: float = 0.02,
) -> ValidationReport: ...
```

```python
# src/nixie_ai/validation/gltf_validator.py
class KhronosReport(BaseModel):
    available: bool
    passed: bool
    num_errors: int = 0
    num_warnings: int = 0
    messages: list[str] = Field(default_factory=list)
    raw: dict[str, Any] | None = None

def run_gltf_validator(target_path: Path, validator_bin: Path | None) -> KhronosReport: ...
```

```python
# src/nixie_ai/validation/postprocessor.py
def postprocess_glb_to_engine_safe(
    glb_path: Path,
    out_dir: Path,
    asset_name: str = "model",
    center_bottom_pivot: bool = True,
) -> tuple[Path, Path]:
    """
    1. Load model.glb via pygltflib.
    2. Inject box-projected TEXCOORD_0 (VEC2 FLOAT) into any primitive missing UVs.
    3. Center bottom-center pivot to (0, 0, 0) (min_y == 0.0, centered X/Z) if needed.
    4. Rewrite model.glb and unpack model.gltf + model.bin with relative uri="model.bin".
    Returns (gltf_path, glb_path).
    """
    ...
```

### 8.4. Database Schema — Supabase PostgreSQL / SQLite (`src/nixie_ai/core/session_store.py`)

```sql
CREATE TABLE IF NOT EXISTS sessions (
    session_id TEXT PRIMARY KEY,
    client_id TEXT NOT NULL DEFAULT 'default',
    style_preset TEXT NOT NULL,
    output_root TEXT NOT NULL,
    current_version INTEGER NOT NULL DEFAULT 0,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS messages (
    id SERIAL PRIMARY KEY,          -- SQLite: INTEGER PRIMARY KEY AUTOINCREMENT
    session_id TEXT NOT NULL REFERENCES sessions(session_id),
    asset_group_id TEXT,
    role TEXT NOT NULL,             -- 'user' | 'assistant' | 'system'
    content TEXT NOT NULL,
    version INTEGER,
    created_at TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS versions (
    id SERIAL PRIMARY KEY,          -- SQLite: INTEGER PRIMARY KEY AUTOINCREMENT
    session_id TEXT NOT NULL REFERENCES sessions(session_id),
    version INTEGER NOT NULL,
    parent_version INTEGER,         -- NULL for new_asset, vN for refine
    asset_group_id TEXT NOT NULL,
    asset_label TEXT,
    language TEXT DEFAULT 'en',     -- detected prompt language ('en', 'ru', ...)
    backend_used TEXT NOT NULL,     -- 'sculta' | 'blender'
    prompt TEXT NOT NULL,
    script_code TEXT NOT NULL,
    asset_dir TEXT NOT NULL,
    gltf_path TEXT NOT NULL,
    glb_path TEXT NOT NULL,
    preview_path TEXT,
    glb_url TEXT,                   -- HTTPS URL (Supabase S3 or /assets/...)
    gltf_bundle_url TEXT,           -- HTTPS URL to zip (.gltf + .bin + textures/)
    preview_url TEXT,               -- HTTPS URL to preview.png
    triangles INTEGER NOT NULL,
    vertices INTEGER NOT NULL,
    materials INTEGER NOT NULL,
    bounds_json TEXT NOT NULL,
    elapsed_sec REAL NOT NULL,
    created_at TEXT NOT NULL,
    UNIQUE(session_id, version)
);

CREATE TABLE IF NOT EXISTS jobs (
    job_id TEXT PRIMARY KEY,
    session_id TEXT NOT NULL REFERENCES sessions(session_id),
    status TEXT NOT NULL,           -- 'queued' | 'building' | 'done' | 'failed'
    progress REAL NOT NULL DEFAULT 0.0,
    queue_position INTEGER NOT NULL DEFAULT 0,
    intent TEXT,                    -- 'refine' | 'new_asset' | 'chat_only'
    assistant_reply TEXT,
    version INTEGER,
    backend_used TEXT,
    result_json TEXT,
    error_code TEXT,                -- e.g. 'provider_rate_limited', 'validation_failed'
    error_message TEXT,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL
);
```

### 8.5. HTTP API Contracts & Auth (`src/nixie_ai/api/schemas.py`)

All protected endpoints expect header `X-API-Key: <NIXIE_SERVER_API_KEY>` (when `NIXIE_SERVER_API_KEY` is empty, auth is disabled for local dev). Clients may also send optional `X-Client-ID: <uuid>` (auto-generated by each engine installation) to isolate `GET /models` and `DELETE /sessions/{id}` per client, while `max_requests_per_min` enforces per-client / per-IP rate limiting.

| Method | Endpoint | Request (Key Fields) | Response |
|---|---|---|---|
| `GET` | `/health` | — *(public healthcheck + `SELECT 1` DB keep-alive)* | `{"status":"ok","sculta_found":bool,"blender_found":bool,"available_backends":["sculta","blender"],"storage_backend":"s3\|local","db_backend":"postgres\|sqlite"}` |
| `POST` | `/sessions` | `{"style_preset":"low_poly_stylized","output_root":null}` | `201` `SessionResponse` (`session_id`, `current_version=0`) |
| `DELETE` | `/sessions/{id}` | — | `200` `{"deleted":true,"session_id":"..."}` (deletes session, messages, versions, jobs, and S3 objects) |
| `POST` | `/sessions/{id}/messages` | `{"prompt":"...","backend":"auto","mode":"auto","quality":"draft","generate_textures":false,"poly_budget":10000}` | `202` `{"job_id":"...","session_id":"...","status":"queued"}` |
| `GET` | `/jobs/{job_id}` | — | `status`, `progress`, `queue_position`, `intent` (`refine\|new_asset\|chat_only`), `asset_group_id`, `detected_language`, `assistant_reply`, `version`, `backend_used`, `assets` (`glb_url`, `gltf_bundle_url`, `preview_url`, local paths), `stats`, `error_code`, `error` |
| `GET` | `/sessions/{id}/history` | — | `session`, `messages`, `versions` |
| `POST` | `/sessions/{id}/rollback/{ver}` | — | `{"session_id":"...","current_version":ver,"glb_url":"...","gltf_bundle_url":"...","preview_url":"..."}` |
| `GET` | `/models` | `?limit=100` | `{"count":int,"models":[...]}` |
| `GET` | `/assets/{asset_id}/{filename}` | — | Direct static file serving when `storage_backend=local` |

### 8.6. Verified CLI Commands & Reference `well.sculta`

**Sculta CLI (verified on `sculta 0.4.6 WASM`, Windows):**
```powershell
sculta eval --scene --strict --critique --json --out model.glb --render .nixie/preview.png --size 1024 script.sculta
```
*Note:* `--scene` is required (without it, only the last modified object is exported); comments in `.sculta` must use `#` (not `//`).

**Headless Blender CLI (verified on `Blender 5.3.0`, Windows):**
```powershell
blender --background --factory-startup --python-exit-code 1 --python blender_runtime/runner.py -- --script script.py --out output_dir
```

**Verified Reference `well.sculta` (716 tris, 1056 verts, 12 materials, 25 ms build, `watertight=true`):**
```sculta
# Medieval stone well with wooden bucket, hollow stone ring, posts, crank roller, and gable roof

# 1. Stone platform and hollow stone well wall
platform = cyl(1.20, 0.20, segs=12) | align_z0(0) | mat("stone_dark", color=(0.28, 0.29, 0.31), roughness=0.9)
well_wall = (cyl(0.95, 0.88, segs=12) | cut(cyl(0.72, 1.00, segs=12))) | on(platform) | mat("stone", color=(0.45, 0.46, 0.48), roughness=0.88)
well_rim = (cyl(1.03, 0.12, segs=12) | cut(cyl(0.70, 0.20, segs=12))) | on(well_wall) | mat("stone_dark", color=(0.32, 0.33, 0.36), roughness=0.86)
water = cyl(0.70, 0.16, segs=12) | align_z0(0.45) | mat("water", color=(0.12, 0.44, 0.62), roughness=0.12, metallic=0.05)

# 2. Wooden side posts supporting the roof
post_left = box(0.14, 0.14, 1.85, at=(-0.84, 0.0, 0.0)) | align_z0(0.20) | bevel("vertical", 0.015) | mat("wood", color=(0.48, 0.29, 0.15), roughness=0.82)
post_right = box(0.14, 0.14, 1.85, at=(0.84, 0.0, 0.0)) | align_z0(0.20) | bevel("vertical", 0.015) | mat("wood", color=(0.48, 0.29, 0.15), roughness=0.82)

# 3. Top beam, roller axle, and iron crank handle
top_beam = box(1.90, 0.18, 0.14) | align_z0(2.00) | mat("wood_dark", color=(0.28, 0.17, 0.09), roughness=0.82)
roller = cyl(0.10, 1.56, segs=10, axis=x) | align(z, center, 1.68) | mat("wood_dark", color=(0.28, 0.17, 0.09), roughness=0.82)
crank_axle = cyl(0.035, 0.35, segs=8, axis=x, at=(0.98, 0.0, 0.0)) | align(z, center, 1.68) | mat("iron", color=(0.20, 0.21, 0.23), roughness=0.35, metallic=0.85)
crank_arm = box(0.04, 0.05, 0.24, at=(1.13, 0.0, 0.0)) | align(z, max, 1.70) | mat("iron", color=(0.20, 0.21, 0.23), roughness=0.35, metallic=0.85)
crank_grip = cyl(0.03, 0.16, segs=8, axis=x, at=(1.21, 0.0, 0.0)) | align(z, center, 1.48) | mat("wood_dark", color=(0.28, 0.17, 0.09), roughness=0.82)

# 4. Hollow gable roof and ridge beam resting cleanly on top_beam
roof = extrude2d([(-1.26, -0.04), (0.0, 0.88), (1.26, -0.04), (1.14, -0.14), (0.0, 0.72), (-1.14, -0.14)], -1.10, 1.10) | rot(90, 0, 0) | align_z0(2.02) | mat("roof", color=(0.62, 0.20, 0.16), roughness=0.72)
ridge_beam = box(0.14, 2.24, 0.12) | align_z0(2.86) | mat("wood_dark", color=(0.28, 0.17, 0.09), roughness=0.82)

# 5. Hanging rope and hollow wooden bucket
rope = cyl(0.022, 0.65, segs=8) | align(z, max, 1.62) | mat("rope", color=(0.76, 0.68, 0.50), roughness=0.95)
bucket = (cone(0.18, 0.22, 0.34, segs=10) | cut(cone(0.15, 0.19, 0.30, segs=10) | move(0, 0, 0.06))) | align(z, max, 1.00) | mat("wood", color=(0.52, 0.32, 0.16), roughness=0.80)
bucket_band = (cyl(0.226, 0.045, segs=10) | cut(cyl(0.195, 0.07, segs=10))) | align(z, max, 0.98) | mat("iron", color=(0.20, 0.21, 0.23), roughness=0.35, metallic=0.85)

# 6. Decorative stones around the base
rock1 = box(0.32, 0.26, 0.20, at=(1.15, 0.55, 0.0)) | bevel("all", 0.06) | align_z0(0) | mat("stone", color=(0.45, 0.46, 0.48), roughness=0.9)
rock2 = box(0.28, 0.24, 0.16, at=(-1.10, -0.60, 0.0)) | rot(0, 0, 25) | bevel("all", 0.05) | align_z0(0) | mat("stone_dark", color=(0.32, 0.33, 0.36), roughness=0.9)
```
