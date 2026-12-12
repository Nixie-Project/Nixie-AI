<h1 align="center">NIXIE AI</h1>

<p align="center">
  <strong>Standalone cloud & CLI AI module for generating Engine-Safe 3D models (glTF 2.0 / GLB) from text prompts for Nixie / Pixel Engine.</strong>
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-features">Features</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-repository-structure">Structure</a> •
  <a href="#-quick-start-and-cli">Quick Start & CLI</a> •
  <a href="#-http-api">HTTP API</a> •
  <a href="#-roadmap">Roadmap</a> •
  <a href="docs/ARCHITECTURE.md">v2 Architecture & Tasks</a> •
  <a href="docs/BLUEPRINT.md">Master Blueprint</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.11+"/>
  <img src="https://img.shields.io/badge/FastAPI-Async_API-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/3D_Engines-Sculta_%2B_Blender-F5792A?style=flat-square&logo=blender&logoColor=white" alt="Sculta + Blender"/>
  <img src="https://img.shields.io/badge/Backend-Supabase_%2B_HF_Spaces-3ECF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase + HF Spaces"/>
  <img src="https://img.shields.io/badge/Format-glTF_2.0_%2F_GLB-4B32C3?style=flat-square" alt="glTF 2.0 / GLB"/>
  <img src="https://img.shields.io/badge/Compute-CPU--Only_(%240_Stack)-222222?style=flat-square" alt="CPU-Only $0 Stack"/>
</p>

> [!NOTE]
> **Day 0 Foundation:** We are rebuilding **Nixie-AI v2** cleanly from scratch as a two-engineer team. Read **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** for the full file-by-file breakdown, frozen v2 contracts, and live sprint task checkboxes, and **[docs/BLUEPRINT.md](docs/BLUEPRINT.md)** for the original engineering specification and prompt design.

---

## 🌟 Overview

**Nixie AI** is a CPU-only Python service and CLI tool that turns natural-language prompts (e.g., `medieval stone well with wooden bucket`) into validated, game-ready static 3D models exported in two consistent formats:

- `model.gltf` + `model.bin` + optional `textures/*.png` (using relative URIs, plus `bundle.zip` for HTTP download);
- `model.glb` — a self-contained binary container normalized to the exact same geometry.

Instead of relying on heavy local 3D diffusion models or requiring a GPU, Nixie-AI v2 uses a **Hybrid Dual-Backend (`Sculta` + `Headless Blender`)** driven by an automatic LLM failover cascade (**Gemini 3.8 → 2.5 → NVIDIA NIM Free**) and deployed on a **$0/month cloud stack** (Hugging Face Spaces (Gradio + FastAPI) + Supabase PostgreSQL & S3 Storage + Doppler).

---

## ✨ Features

*Planned v2 capabilities:*

- **Hybrid Dual-Backend (`Auto` Router):**
  - **Sculta (`sculta-3d`)** *(default for buildings, furniture, props, hard-surface)*: pure-Rust/WASM CAD/polyhedral engine (~0.5s build + 4-view render), strict watertight CSG booleans, and deterministic `--critique` intersection checks.
  - **Headless Blender (`scene_helpers.py`)** *(for organics & baked PNG textures)*: `bmesh` DSL with world bounding-box alignment (`place_on_ground`, `place_on_top`, `attach_to_side`) and Cycles CPU texture baking into `textures/*.png`.
- **Chat-Based Refinement & Backend Pinning:** users iterate on models via chat (*"make the roof taller, paint it green"*) and roll back to any version (`v1`, `v2`, ...). Refinements automatically stay pinned to the backend (`sculta` or `blender`) that created `v1`.
- **Shared Engine-Safe Post-Processor & Validator:** guarantees `Y-up`, bottom-center pivot `(0, 0, 0)`, triangles only (`mode == 4`), `POSITION` / `NORMAL` / `TEXCOORD_0` (auto-injecting box UVs when missing), `model.glb` + `model.gltf`/`model.bin` parity, and optional Khronos `glTF-Validator` verification.
- **Automatic LLM Rate-Limit Failover:** `LiteLLMClient` seamlessly steps down `Gemini 3.8 → 3.6 → 3.5 → 3.1-lite → 2.5 → NVIDIA NIM Free` on `429 RateLimit` errors, plus up to 3 self-healing retries via `Fixer LLM` and optional `VLM Visual Critic` checks on `preview.png`.
- **Zero-Config Cloud & Team Workflow:** secrets synced via **Doppler**, sessions/versions persisted in **Supabase PostgreSQL** (with SQLite fallback for local tests), 3D assets served via HTTPS from **Supabase S3 Storage**, and API access secured by `X-API-Key`.

---

## 🏛️ Architecture

```mermaid
flowchart LR
    Chat["Nixie / Pixel Engine (ImGui) or CLI"] -->|"HTTPS + X-API-Key"| API["FastAPI (Async Jobs)"]
    API --> Orch["Orchestrator + BackendRouter"]
    Orch -->|"Structures / Props"| Sculta["Sculta (eval --strict --critique)"]
    Orch -->|"Organics / Textures"| Blender["AST Sandbox -> Headless Blender"]
    Sculta -->|"Fix Loop"| Fixer["Auto-Fixer LLM"]
    Blender -->|"Fix Loop"| Fixer
    Sculta --> Post["Shared Post-Processor + Geometry Validator"]
    Blender --> Post
    Post --> Store["Supabase Postgres + S3 Storage (HTTPS URLs)"]
```

All backends implement the unified `BaseGeneratorBackend` contract (Strategy pattern), keeping the FastAPI server and C++ engine completely decoupled from how each 3D asset is assembled.

---

## 📁 Repository Structure

*Target v2 layout — see Section 4 of [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for a detailed breakdown of every file.*

```text
Nixie-AI/
├── configs/
│   ├── default.yaml               # Primary models, fallback chains, timeouts, limits
│   └── styles.yaml                # Art-direction presets (low_poly_stylized, voxel_like, realistic_pbr)
├── docs/
│   ├── ARCHITECTURE.md            # v2 architecture, file breakdown, frozen contracts & task checkboxes
│   └── BLUEPRINT.md               # Original master blueprint, DSL design & prompt drafts
├── prompts/                       # System prompts (Sculta, Blender, Planner, Refiner, Fixer, Critic) + few-shot examples
├── blender_runtime/               # Scripts executed inside Blender Python (scene_helpers, preview_render, runner)
├── src/nixie_ai/
│   ├── config.py                  # Settings (default.yaml + Doppler / .env + tool auto-discovery)
│   ├── main.py                    # FastAPI app factory & lifespan
│   ├── api/                       # HTTP routes (/health, /sessions, /jobs, /models, /assets) + X-API-Key auth
│   ├── core/                      # Orchestrator, JobManager, SessionStore (Postgres + SQLite fallback)
│   ├── storage/                   # AssetStorage (Supabase S3 via boto3 + LocalAssetStorage)
│   ├── llm/                       # LiteLLMClient (failover cascade), MockLLMClient, PromptLoader, parsers
│   ├── security/                  # AST Sandbox for Blender scripts
│   ├── backends/                  # BaseGeneratorBackend, ScultaBackend, BlenderProceduralBackend, BackendRouter
│   ├── validation/                # PostProcessor (GLB->glTF+bin, auto-UV), geometry_checks, gltf_validator
│   └── cli/                       # Typer CLI (doctor, run-script, gen, serve, batch)
├── scripts/                       # Smoke tests and starter batch prompt lists
├── tests/                         # Unit and end-to-end integration tests
├── app.py                         # Hugging Face Spaces entrypoint (FastAPI + Gradio /ui on port 7860)
└── pyproject.toml                 # uv project manifest, dependencies, ruff & pytest config
```

---

## 🛠️ Tech Stack

| Component | Tool / Service |
|---|---|
| Language & Package Manager | **Python 3.11+**, **`uv`** |
| API & Schema Validation | **FastAPI**, **Uvicorn**, **Pydantic v2** |
| Database | **Supabase PostgreSQL** (`psycopg`, 500 MB free) + **SQLite** fallback for local tests |
| Asset Storage | **Supabase Storage** (S3-compatible via **`boto3`**, 1 GB free) + local fallback |
| Secrets Management | **Doppler** (`nixie-ai / dev` & `prod`) |
| LLM / VLM Failover | **`litellm`** (**Gemini 3.8→2.5** → **NVIDIA NIM Free**) |
| 3D Engines (CPU-Only) | **Sculta (`sculta-3d`)** + **Headless Blender** |
| glTF Processing & Validation | **`pygltflib`**, **`trimesh`**, **`Pillow`**, **Khronos `glTF-Validator`** |
| Hosting | **Hugging Face Spaces (Gradio + FastAPI)** (`CPU Basic`, 2 vCPU, 16 GB RAM, `$0/mo`) |
| CLI & Tooling | **`typer`**, **`rich`**, **`pytest`**, **`ruff`** |

---

## 🚀 Quick Start and CLI

### Team Setup (Day 0)
```powershell
git clone https://github.com/Nixie-Project/Nixie-AI.git
cd Nixie-AI
uv sync

# Connect shared secrets via Doppler (no .env sharing needed)
winget install Doppler.doppler
doppler login
doppler setup   # select project: nixie-ai, config: dev
```

### Target CLI Commands
```powershell
# Check installed tools (Sculta, Blender, glTF-Validator) and config
doppler run -- uv run nixie-ai doctor

# Generate a model using the Auto backend router (Sculta for structures/props, Blender for organics/textures)
doppler run -- uv run nixie-ai gen "medieval stone well with wooden bucket" --backend auto --out GeneratedModels/well_001

# Start the FastAPI server (Swagger UI at http://127.0.0.1:8000/docs)
doppler run -- uv run nixie-ai serve --host 127.0.0.1 --port 8000

# Batch generation across CPU workers (Sprint 3)
doppler run -- uv run nixie-ai batch scripts/batch_prompts_starter.txt --workers 4 --backend auto --variations 3
```

---

## 🌐 HTTP API

*Target interface for Nixie / Pixel Engine (pass header `X-API-Key: <NIXIE_SERVER_API_KEY>` when enabled):*

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | Check readiness of Sculta, Blender, storage, DB, and available backends |
| `POST` | `/sessions` | Create a new chat session |
| `POST` | `/sessions/{id}/messages` | Submit a prompt or refinement (`backend`: `auto\|sculta\|blender`; returns `202` + `job_id`) |
| `GET` | `/jobs/{job_id}` | Poll job status (`building` → `done`) and retrieve HTTPS asset URLs (`glb_url`, `gltf_bundle_url`, `preview_url`) |
| `GET` | `/sessions/{id}/history` | Retrieve chat messages and all generated versions in the session |
| `POST` | `/sessions/{id}/rollback/{version}` | Roll back the active model to a previous version |
| `GET` | `/models` | Catalog of all generated assets and preview URLs |
| `GET` | `/assets/{asset_id}/{filename}` | Direct asset download when `NIXIE_STORAGE_BACKEND=local` |

---

## 🗺️ Roadmap

- **Day 0 (Done):** Clean `uv` skeleton, free cloud stack provisioned (Supabase Postgres + S3 Storage, Doppler, Gemini + NVIDIA NIM), frozen v2 contracts & sprint tracker in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).
- **Sprint 1:** Core contracts & `LiteLLMClient` failover, `PostProcessor`, `ScultaBackend`, `BackendRouter`, Supabase `SessionStore` + `S3AssetStorage`, `ast_sandbox`, `geometry_checks`, `PromptLoader`, and upgraded `scene_helpers.py`.
- **Sprint 2:** Cloud FastAPI server (`X-API-Key`), Typer CLI, `Planner LLM`, `VLM Visual Critic`, prompt/few-shot library, and **Hugging Face Spaces (Gradio + FastAPI)** deployment.
- **Sprint 3:** Blender procedural texture baking (`textures/*.png`), parallel `nixie-ai batch`, HTML asset gallery, and full C++ engine integration.
