<h1 align="center">NIXIE AI</h1>

<p align="center">
  <strong>Standalone AI module and service for generating 3D models (glTF 2.0 / GLB) from text prompts for the Pixel Engine game engine.</strong>
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-features">Features</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-repository-structure">Structure</a> •
  <a href="#-http-api-and-cli">API & CLI</a> •
  <a href="#-roadmap">Roadmap</a> •
  <a href="docs/BLUEPRINT.md">Full Blueprint</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.11+"/>
  <img src="https://img.shields.io/badge/FastAPI-Async_API-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Blender-4.2_LTS_(Headless)-F5792A?style=flat-square&logo=blender&logoColor=white" alt="Blender 4.2 LTS"/>
  <img src="https://img.shields.io/badge/Format-glTF_2.0_%2F_GLB-4B32C3?style=flat-square" alt="glTF 2.0 / GLB"/>
  <img src="https://img.shields.io/badge/Compute-CPU--Only_(No_Local_GPU)-222222?style=flat-square" alt="CPU-Only"/>
</p>

> [!NOTE]
> This repository is currently in the architecture and initialization stage. The full specification, prompts, DSL design, and development checklist live in [docs/BLUEPRINT.md](docs/BLUEPRINT.md).

---

## 🌟 Overview

**Nixie AI** is a standalone Python service and CLI tool that builds static 3D models from a text prompt (for example, `Generate a low-poly wooden house with a red roof`) and exports them simultaneously in two consistent representations:

- `model.gltf` + `model.bin` + `textures/*.png` (with relative paths);
- `model.glb` — a self-contained binary container exported from the exact same scene.

The module operates on an **LLM + Headless Blender** architecture: all 3D assembly, part alignment, UV unwrapping, texture baking, and export happen locally on a standard CPU without a local GPU, while external calls only go to LLM / VLM APIs.

---

## ✨ Features

*Planned capabilities:*

- **No Local GPU Required:** generation via text/multimodal LLM APIs + background `Blender 4.2 LTS --background`.
- **Clean DSL (`scene_helpers.py`):** instead of fragile raw `bpy`, the LLM uses high-level helpers with world bounding-box alignment (`place_on_ground`, `place_on_top`, `attach_to_side`, `add_gable_roof`, `boolean_cut`).
- **Chat-Based Model Refinement in the ImGui Editor:** because each model is described by a Python script, users can request iterative edits (*"make the roof steeper, add a chimney"*) and roll back to previous versions (`v1`, `v2`, ...).
- **Engine-Safe Profile & Auto-Validation:** forced triangulation, Y-up, bottom-center pivot `(0, 0, 0)`, mandatory `POSITION` / `NORMAL` / `TEXCOORD_0` attributes, and validation via the official **Khronos `glTF-Validator`**.
- **Self-Healing & VLM Critic:** automatic traceback-driven retries (up to 3 attempts) plus visual inspection of a 2×2 four-angle render through a VLM.
- **Security (AST Sandbox):** static AST verification of generated code before launching Blender, import allowlisting, execution timeouts, and polygon safety limits.
- **High-Throughput Batch Generation:** parallel execution of prompt lists across CPU cores with variations and automatic HTML preview gallery generation.

---

## 🏛️ Architecture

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

The architecture is built around a `BaseGeneratorBackend` interface (Strategy pattern), making it possible to plug in an `ImageTo3DBackend` (for organics and characters) alongside the primary procedural `BlenderProceduralBackend` later without changing the engine-facing API.

---

## 📁 Repository Structure

*Target layout — see Section 3 of [docs/BLUEPRINT.md](docs/BLUEPRINT.md) for a detailed description of every file.*

```text
Nixie-AI/
├── docs/
│   └── BLUEPRINT.md               # Full architectural and engineering guide
├── configs/                       # YAML configs for LLM models, budgets, and styles
├── prompts/                       # System prompts (Planner, Coder, Refiner, Fixer, Critic) + few-shot examples
├── blender_runtime/               # Scripts executed inside Headless Blender (scene_helpers, preview, export)
├── src/nixie_ai/
│   ├── api/                       # FastAPI routes (/sessions, /jobs, /models, /health)
│   ├── core/                      # Orchestrator, JobManager, SQLite SessionStore, CostTracker
│   ├── llm/                       # Unified LLM/VLM client, prompt loader, parsers
│   ├── security/                  # AST Sandbox and resource limits
│   ├── backends/                  # BaseGeneratorBackend, BlenderProceduralBackend, future ImageTo3D stub
│   ├── validation/                # Khronos glTF-Validator + geometry checks (trimesh / pygltflib)
│   └── cli/                       # Typer CLI (gen, batch, serve) and HTML gallery builder
├── scripts/                       # Tool installation scripts and Blender smoke tests
├── tests/                         # Tests for sandbox, scene_helpers, glTF export, and API
└── GeneratedModels/               # Default model output directory (.gitignore)
```

---

## 🛠️ Tech Stack

| Component | Tool |
|---|---|
| Language & Package Manager | **Python 3.11+**, **`uv`** |
| API & Schema Validation | **FastAPI**, **Uvicorn**, **Pydantic v2** |
| Session Storage | **SQLite** |
| LLM / VLM Providers | **`litellm`** (Gemini, Claude, GPT, DeepSeek, Ollama) |
| 3D Assembly & Export | **Blender 4.2 LTS** (Headless CPU) |
| glTF Inspection & Validation | **Khronos `glTF-Validator`**, **`trimesh`**, **`pygltflib`**, **`Pillow`** |
| CLI | **`typer`**, **`rich`** |

---

## 🚀 HTTP API and CLI

*Target interface:*

### CLI
```bash
# Single model generation
uv run nixie-ai gen "low-poly wooden house with a red roof" --out GeneratedModels/house_001 --textures

# Batch generation from a prompt list across 4 CPU workers
uv run nixie-ai batch scripts/batch_prompts_starter.txt --workers 4 --quality draft --variations 3

# Start local HTTP server for Pixel Engine
uv run nixie-ai serve --host 127.0.0.1 --port 8000
```

### Core Endpoints for Pixel Engine (ImGui Chat) Integration

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | Check readiness of the service, Blender, and `glTF-Validator` |
| `POST` | `/sessions` | Create a new chat session |
| `POST` | `/sessions/{id}/messages` | Send a prompt or model edit (`202 Accepted` + `job_id`) |
| `GET` | `/jobs/{job_id}` | Poll job status (`building` → `done`) and retrieve `.gltf` / `.glb` paths |
| `POST` | `/sessions/{id}/rollback/{version}` | Roll back to a previous model version in the session |
| `GET` | `/models` | Catalog of generated assets and preview renders |

---

## 🗺️ Roadmap

- **Phase 0:** Initialize `uv` project, install Blender 4.2 LTS and `glTF-Validator`, run headless cube export smoke test.
- **Phase 1:** Implement core DSL `scene_helpers.py`, `ast_sandbox.py`, 2×2 preview renderer, `nixie-ai gen` CLI, and test the first 15 prompts.
- **Phase 2:** Add `Planner LLM`, `VLM Visual Critic`, procedural materials with Cycles CPU baking into `textures/*.png`, and geometry checks.
- **Phase 3:** Build FastAPI server, SQLite chat versioning, and integration with Pixel Engine's ImGui chat and glTF loader.
- **Phase 4:** Implement parallel `batch` mode, token cost tracking, and HTML asset gallery.

The detailed checklist, draft prompts, output format specification, and list of known Blender gotchas are collected in **[docs/BLUEPRINT.md](docs/BLUEPRINT.md)**.
