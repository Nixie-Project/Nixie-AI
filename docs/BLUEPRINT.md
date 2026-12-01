# Nixie AI — Complete Architectural and Engineering Guide (Master Blueprint)

> [!NOTE]
> This document is a self-contained "future-self cheat sheet" for building the standalone **Nixie AI** module for generating 3D models (glTF 2.0 / GLB) for a friend's game engine **Pixel Engine** (repository `Nixie-Engine`). The `Nixie-AI` repository lives separately from the engine's C++ codebase.

---

## 1. Project Context and Philosophy (`Nixie AI`)

### 1.1. Goals and Boundaries of Responsibility
**Pixel Engine** (`Nixie-Engine`) is a modular 3D engine and scene editor built with C++17 / OpenGL 3.3 Core / Dear ImGui. Initially, it supports loading `.obj` files and raster textures, while your friend implements the glTF 2.0 / GLB loader and the ImGui chat panel on their side.

**Your area of responsibility (`Nixie-AI`):**
- A standalone service + CLI for generating and iteratively editing 3D assets from text prompts.
- Guaranteed valid export of every model in **two formats simultaneously** from the same geometry:
  1. Unpacked `model.gltf` + `model.bin` + `textures/*.png` (using relative paths).
  2. Self-contained binary container `model.glb` (everything bundled into a single file).
- Programmatic post-processing, axis/pivot normalization, polygon budget control, and automatic validation via Khronos `glTF-Validator`.
- A clean HTTP API for integration with the engine's ImGui chat, plus a CLI for high-throughput batch generation.

**What you do NOT do:**
- You do not write C++ code, OpenGL shaders, the glTF importer, or the ImGui panel.
- You do not train 3D neural networks from scratch or assemble a multi-gigabyte "text ↔ glTF" dataset (the `Pixel_Engine_AI_Module` specification explicitly allows using LLMs + procedural generation without training from scratch).

### 1.2. Why the `LLM + Headless Blender` Approach Was Chosen
1. **Zero local GPU requirements.** All 3D assembly, UV unwrapping, texture baking, and exporting run on a regular CPU inside headless Blender (`--background`). The only external calls are standard text/multimodal requests to an LLM API.
2. **Rock-bottom cost for mass generation ("make as many models as possible").** One model costs roughly 1–3 text LLM calls (fractions of a cent or free on free-tier quotas), unlike commercial 3D generators (Meshy/Tripo/Rodin) where each generation costs around \$0.20–\$0.50.
3. **A killer feature for the in-engine chat.** Because the "source code" of a model is a readable Python script, a user in the chat can iteratively refine an object (*"add a chimney on the roof, make the porch wider, and repaint the walls dark oak"*). The LLM edits the existing script instead of regenerating a random mesh from scratch.
4. **Clean low-poly geometry and 100% valid glTF 2.0.** Unlike neural marching-cubes meshes that produce messy "triangle soup" with tens of thousands of polygons, procedural code builds crisp, lightweight geometry with clean materials.
5. **Future-proof architecture.** The generation module is built behind a unified backend interface: when organic assets (characters, animals, monsters) are needed later, a second backend (`ImageTo3DBackend` via a cloud API or rented GPU worker) can be plugged in without changing a single line of the engine-facing API.

---

## 2. System Architecture

### 2.1. Overall Generation Pipeline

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

### 2.2. Asynchronous Generation and Chat Refinement Cycle (`sequenceDiagram`)

```mermaid
sequenceDiagram
    actor User as User (in Pixel Engine)
    participant Engine as Pixel Engine (ImGui + C++ HTTP)
    participant API as Nixie AI (FastAPI)
    participant Worker as Pipeline Worker
    participant LLM as LLM / VLM API
    participant Blender as Headless Blender

    User->>Engine: Enters "low-poly wooden house with a red roof"
    Engine->>API: POST /sessions/{id}/messages (prompt)
    API-->>Engine: 202 Accepted { job_id, status: "queued" }

    loop Polling every 500-1000 ms (without blocking Render Loop)
        Engine->>API: GET /jobs/{job_id}
        API-->>Engine: { status: "building", step: "running_blender", progress: 0.55 }
    end

    Worker->>LLM: Planner -> Coder (script generation)
    LLM-->>Worker: script_v1.py
    Worker->>Blender: blender -b --python runner.py
    Blender-->>Worker: model.gltf + model.glb + preview_grid.png
    Worker->>LLM: VLM Critic (inspect preview_grid.png)
    LLM-->>Worker: OK (or list of fixes -> retry loop)
    Worker->>Worker: Khronos glTF-Validator + save version v1

    Engine->>API: GET /jobs/{job_id}
    API-->>Engine: { status: "done", gltf_path, glb_path, assistant_reply, stats }
    Engine->>Engine: Loads model.glb into Viewport and prints reply in chat

    User->>Engine: Types "Add a stone chimney and make the roof steeper"
    Engine->>API: POST /sessions/{id}/messages (mode: "refine")
    API->>Worker: Loads script_v1.py + new prompt -> generates script_v2.py
    Worker-->>API: model.glb (v2)
    API-->>Engine: { status: "done", version: 2, glb_path }
```

### 2.3. `Strategy` Pattern for Backend Extensibility

So that your friend's engine never needs to know *how* a 3D model was generated internally, all generation is hidden behind an abstract base class:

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
        """Creates valid model.gltf (+ bin/textures) and model.glb inside work_dir."""
        ...
```

Implementations:
- **`BlenderProceduralBackend`** (primary for now) — Planner → Coder → AST Sandbox → Headless Blender + `scene_helpers.py` → VLM Critic → Validator.
- **`ImageTo3DBackend`** (future extension) — Text → Image (Flux/SDXL) → Image-to-3D (Hunyuan3D 2.1 / TRELLIS / Meshy API) → Mesh Decimator & Normalizer → Validator.

---

## 3. Full `Nixie-AI` Repository Structure

The repository is maintained **separately** from `Nixie-Engine` so that Python dependencies, the Blender environment, and prompts do not clutter the C++ build.

```text
Nixie-AI/
├── pyproject.toml                   # Dependencies (uv / poetry / pip), CLI entrypoints, ruff/pytest config
├── .env.example                     # Template for API keys, Blender path, and resource limits
├── .gitignore
├── Dockerfile                       # Optional CPU container with Python + Blender 4.2 LTS + gltf-validator
├── README.md                        # Quick start, CLI and server launch commands
│
├── docs/
│   └── BLUEPRINT.md                 # This document (architectural and engineering guide)
│
├── configs/
│   ├── default.yaml                 # LLM model settings, timeouts, poly_budget, paths
│   └── styles.yaml                  # Style presets (low_poly_stylized, voxel_like, realistic_pbr)
│
├── prompts/                         # All system prompts and examples extracted out of Python code
│   ├── planner_system.md            # Architect role: decomposes prompt into a JSON part blueprint
│   ├── coder_system.md              # Blender engineer role + scene_helpers.py API reference
│   ├── refiner_system.md            # Instructions for targeted edits to an existing script in chat
│   ├── fixer_system.md              # Instructions for fixing Python tracebacks and validation errors
│   ├── critic_system.md             # Visual critic checklist for the 4-view render
│   └── few_shot_examples/           # Reference "prompt -> script" pairs to boost LLM quality
│       ├── 01_wooden_house.py
│       ├── 02_pine_tree.py
│       ├── 03_medieval_well.py
│       └── 04_wooden_crate.py
│
├── blender_runtime/                 # Code imported and executed INSIDE Blender Python
│   ├── __init__.py
│   ├── runner.py                    # Entry point for `blender -b --python runner.py -- ...`
│   ├── scene_helpers.py             # Main DSL over bpy (primitives, alignment, UV, bake, export)
│   ├── preview_render.py            # Renders 4 views (Front/Side/Back/Iso) into a 2x2 grid on CPU
│   ├── procedural_materials.py      # Procedural node shaders (wood, stone, brick, roof_tiles)
│   └── export_profile.py            # Strict glTF/GLB export settings for Pixel Engine
│
├── src/
│   └── nixie_ai/
│       ├── __init__.py
│       ├── config.py                # Pydantic Settings (.env + default.yaml)
│       ├── main.py                  # FastAPI entry point + lifespan
│       │
│       ├── api/                     # HTTP layer for Pixel Engine (ImGui chat)
│       │   ├── routes_health.py
│       │   ├── routes_sessions.py   # Session creation, message sending, history, rollback
│       │   ├── routes_jobs.py       # Async generation job status
│       │   ├── routes_models.py     # List of generated models and their metadata
│       │   └── schemas.py           # Request/Response DTOs
│       │
│       ├── core/                    # Orchestration, session memory, job queue
│       │   ├── orchestrator.py      # Core state machine: Plan -> Code -> Run -> Critic -> Validate
│       │   ├── job_manager.py       # Background jobs (asyncio / ProcessPoolExecutor) + statuses
│       │   ├── session_store.py     # SQLite store for chat sessions and script versions (v1, v2, ...)
│       │   └── cost_tracker.py      # Token, generation cost, and execution time tracking
│       │
│       ├── llm/                     # Abstraction over LLM providers
│       │   ├── client.py            # Unified client (LiteLLM or custom Gemini/OpenAI/Anthropic adapter)
│       │   ├── prompt_loader.py     # Prompt assembly + auto-generated docs from scene_helpers.py
│       │   └── parsers.py           # Extracting Python code from markdown blocks and JSON from responses
│       │
│       ├── security/                # Host protection from arbitrary LLM-generated code
│       │   ├── ast_sandbox.py       # AST verification of imports, forbidden calls, and attributes
│       │   └── resource_limits.py   # Timeouts, polygon and memory limits
│       │
│       ├── backends/                # Generation strategies
│       │   ├── base.py
│       │   ├── blender_procedural.py
│       │   └── future_img23d.py     # Stub/interface for future Image-to-3D backend
│       │
│       ├── validation/              # Post-processing and quality checks
│       │   ├── gltf_validator.py    # Wrapper around the official Khronos glTF-Validator CLI
│       │   ├── geometry_checks.py   # Checks via trimesh/pygltflib (NaN, Y-up, bbox, URIs)
│       │   └── postprocessor.py     # Fixes for minor mismatches (metadata, cleanup)
│       │
│       └── cli/                     # Command-line utilities
│           ├── app.py               # Typer CLI: `nixie-ai gen`, `nixie-ai batch`, `nixie-ai serve`
│           ├── batch_runner.py      # Parallel batch generation from a prompt list
│           └── gallery_builder.py   # Builds a local HTML gallery with model previews
│
├── scripts/                         # Development helper scripts
│   ├── install_tools.ps1            # Installs Blender / glTF-Validator on Windows
│   ├── smoke_test_blender.py        # Verifies headless Blender exports a cube to glb cleanly
│   └── batch_prompts_starter.txt    # Starter set of 50 game prompts for batch testing
│
├── tests/
│   ├── test_ast_sandbox.py          # Tests blocking os.system, open, eval, __subclasses__
│   ├── test_scene_helpers.py        # In-Blender tests for geometry, pivots, and alignment
│   ├── test_gltf_export.py          # Validation of output .gltf/.bin/.glb files
│   └── test_api_flow.py             # FastAPI integration tests with mocked LLM
│
└── GeneratedModels/                 # Default output directory (add to .gitignore)
```

---

## 4. Tech Stack and Environment (CPU-Only / No GPU)

### 4.1. Recommended Stack

| Component | Tool | Purpose |
|---|---|---|
| Language & Package Manager | **Python 3.11+**, **`uv`** | Fast dependency installation, strict typing, clean CLI tooling. |
| Web Server / API | **FastAPI** + **Uvicorn** + **Pydantic v2** | Async HTTP API with OpenAPI docs (`/docs`) — easy to test before your friend's UI is ready. |
| Session & Job Database | **SQLite** (via `aiosqlite` or `sqlite3`) | Zero setup; stores chat history, script versions (`v1`, `v2`), and asset paths. |
| LLM Client | **`litellm`** (or official `google-genai` + `openai` SDKs) | Switch models with a 1-line config change: Gemini, Claude, GPT, DeepSeek, or local Ollama. |
| 3D Assembly Engine | **Blender 4.2 LTS** (Headless) | Free, stable, built-in Khronos-maintained glTF 2.0 exporter, runs on CPU. |
| Geometry Inspection | **`trimesh`**, **`pygltflib`**, **`numpy`**, **`Pillow`** | Inspect glTF/GLB without launching Blender, count triangles, check bbox and textures. |
| Official Validator | **Khronos `glTF-Validator`** (CLI binary) | Reference glTF 2.0 standard check (returns JSON with errors and warnings). |
| CLI | **`typer`** + **`rich`** | Clean progress bars for batch-generating hundreds of models. |

### 4.2. LLM Selection Strategy (Cost Efficiency + Quality)

Split responsibilities between cheap and strong models:

| Pipeline Stage | Model Requirements | Recommended Model Tier |
|---|---|---|
| **Planner** (decomposes prompt into parts and dimensions) | Logic, spatial reasoning | Mid/strong model (Gemini Flash/Pro, GPT-4o-mini/4o, DeepSeek) |
| **Coder / Refiner** (writes code using `scene_helpers` DSL) | Accurate Python without API hallucinations | **Strong coding model** (Claude Sonnet, Gemini Pro, DeepSeek-V3/R1, GPT-4o) |
| **Auto-Fixer** (fixes tracebacks) | Fast error reading and single-line/local edits | Fast/cheap model (or the same coding model with short context) |
| **VLM Critic** (inspects 2×2 preview grid) | Solid visual/geometric understanding | Multimodal model (Gemini Flash/Pro, GPT-4o, Claude Sonnet) |

> [!TIP]
> For **mass generation** of hundreds of assets, support two quality modes:
> - `quality=draft` (no Planner and no VLM critic — 1 request to a fast model): ideal for simple props (crates, barrels, rocks, fences) at a fraction of a cent.
> - `quality=hero` (full Planner + Coder + VLM critic loop): for complex or centerpiece assets (houses, taverns, vehicles, towers).

### 4.3. Installation and Headless Blender Execution Notes

1. Pin specifically to **Blender 4.2 LTS** (a fixed version is critical: `Principled BSDF` material APIs and glTF exporter settings changed between Blender 3.x and 4.x!).
2. **Windows:** `winget install BlenderFoundation.Blender.LTS` (or download a portable ZIP, which is even cleaner — set the path in `.env`, e.g. `BLENDER_BIN=C:/tools/blender-4.2.0/blender.exe`).
3. **Linux / Docker:**
   - Install without GUI dependencies or with minimal `libx11` / `libgl` inside a headless image (`nytimes/blender` or the official tarball from `blender.org`).
4. **Launch command:**
   ```bash
   blender --background --factory-startup --python-exit-code 1 --python blender_runtime/runner.py -- --script /path/to/model.py --out /path/to/output_dir
   ```
   - `--factory-startup` — guarantees a clean startup with no user add-ons or custom preferences.
   - `--python-exit-code 1` — forces Blender to return a non-zero exit code on any Python error (by default Blender may exit with `0` even if the script crashed!).

> [!WARNING]
> For rendering previews in headless mode without a monitor/X11, use **`BLENDER_WORKBENCH`** (instant, ~0.2–0.5s on CPU, ideal for checking silhouettes and alignment) or **`CYCLES` on CPU** (1–3s at low samples `samples=16` for checking colors and textures). The **EEVEE** engine frequently crashes on headless servers without a display/OpenGL context!

---

## 5. glTF 2.0 / GLB Specification and "Engine-Safe Profile" for Pixel Engine

Per the Pixel Engine developer's spec, both output formats are required while the engine itself is still under active development (OpenGL 3.3, basic diffuse textures + color tint). Therefore, **Nixie AI** must enforce a strict compatibility "safe profile."

### 5.1. Output Folder Structure

A dedicated folder is created for each model (following the spec format + optional internal artifacts):

```text
GeneratedModels/
└── house_001/
    ├── model.gltf           # JSON scene description (relative paths!)
    ├── model.bin            # Binary buffers for vertices, normals, UVs, indices
    ├── textures/            # Created if the model has textures
    │   ├── wood.png
    │   └── roof.png
    ├── model.glb            # Self-contained binary (JSON + bin + images embedded)
    └── .nixie/              # Internal AI module artifacts (engine does not need to read these)
        ├── script.py        # Reproducible Blender script
        ├── blueprint.json   # Plan produced by Planner LLM
        ├── preview.png      # 2x2 grid render from 4 angles
        ├── validation.json  # Khronos glTF-Validator report
        └── meta.json        # Prompt, version, triangle count, elapsed time, cost
```

> [!IMPORTANT]
> Store internal files (`script.py`, `preview.png`, `meta.json`) inside a `.nixie/` subfolder within the model directory (or in a separate working directory), so that when your friend's engine scans `GeneratedModels/`, it sees a clean layout matching the spec.

### 5.2. Internal glTF 2.0 Relationships (Validation and Debugging Reference)

- **Geometry:** `Scene → Node → Mesh → Primitive → Accessor → BufferView → Buffer (model.bin)`
- **Materials:** `Primitive.material → Material → pbrMetallicRoughness.baseColorTexture → Texture → Image (textures/*.png) + Sampler`
- **Two formats, one model:** `.glb` is NOT generated by a separate model run. Inside Blender (or via `glTF-Transform` / `pygltflib`), the scene is verified first, then `export_gltf(format='GLTF_SEPARATE')` and `export_gltf(format='GLB')` are invoked on the **exact same** in-memory scene.

### 5.3. "Engine-Safe Profile" (Compatibility Rules for the C++/OpenGL Engine)

Even if your friend has not yet implemented advanced glTF features (instancing, skinning, PBR normal maps, compression), models from Nixie AI must open without crashes:

1. **Axes and coordinate system:** strictly Right-Handed, **Y-up**, `+Z` forward (glTF 2.0 standard). Blender operates in Z-up internally, but with `export_yup=True` and **all transforms applied (`Ctrl+A`)** before export, it rotates coordinates cleanly.
2. **Units and scale:** `1 unit = 1 meter`. Typical props ~0.3–2.0 m, house ~3–8 m.
3. **Pivot (Origin):** always at the bottom-center of the Bounding Box `(0, 0, 0)` — i.e., `min_y == 0.0`, centered at `0.0` on `X` and `Z`. That way, when spawned in the Pixel Engine editor, the model rests cleanly on the ground instead of sinking halfway through the floor.
4. **Triangles only:** forced triangulation of all meshes before export (`primitive.mode == 4` / `TRIANGLES`). No n-gons or quads.
5. **Mandatory vertex attributes:** `POSITION` (`VEC3`, `FLOAT`), `NORMAL` (`VEC3`, `FLOAT`), `TEXCOORD_0` (`VEC2`, `FLOAT` — generate even for untextured models so the C++ loader does not crash on a missing UV buffer!), and `indices` (`UNSIGNED_SHORT` or `UNSIGNED_INT`).
6. **No Draco or exotic extensions:** `export_draco_mesh_compression_enable=False`. Do not use `KHR_materials_transmission`, `KHR_texture_basisu` (KTX2), etc. — stick to glTF 2.0 Core + standard `.png` images.
7. **Materials before full PBR is implemented:** always populate `pbrMetallicRoughness.baseColorFactor` (RGBA `[0..1]`), and when textures are present, `baseColorTexture` referencing `textures/*.png`. Even a simple diffuse shader will immediately display proper colors.
8. **"Single Merged Mesh" vs "Hierarchy" option:** provide a flag in the export config (`merge_meshes: bool = False`). Early in importer development, it may be easier for your friend if the entire model is one or a few simple meshes without deep node nesting or negative scales.
9. **Relative URIs:** inside `model.gltf`, paths must strictly look like `"uri": "model.bin"` and `"uri": "textures/wood.png"`, never `C:\Users\...` or `file:///`.

### 5.4. Automatic Validation Checklist (Pre-Delivery Gatekeeper)

Before marking a job `done`, the Python validator verifies:
- [ ] `gltf_validator` returned `issues.numErrors == 0` for **both** files (`model.gltf` and `model.glb`).
- [ ] All files referenced by `buffers[].uri` and `images[].uri` physically exist on disk at their relative paths.
- [ ] No `NaN` / `Inf` values in coordinates or normals; normal length ≈ `1.0`.
- [ ] The model is non-empty (`triangle_count > 0`) and fits within `poly_budget` (e.g., ≤ 10,000 triangles for low-poly).
- [ ] The bounding box is neither zero-sized nor gigantic (e.g., all dimensions within reasonable bounds `0.05 m .. 100 m`), and `min_y` is near `0.0` (tolerance `1e-3`).

---

## 6. Quality Core: Design of `blender_runtime/scene_helpers.py` (DSL over `bpy`)

### 6.1. Why a DSL Is the Key to Quality
If you force an LLM to write raw `bpy` (`bpy.ops.mesh.primitive_cube_add`, `bmesh`, manual `EDIT/OBJECT` mode switching, `bpy.context.active_object`, manual rotation matrices, and `ShaderNodeTexImage` nodes):
- the LLM constantly confuses Blender 3.x and 4.x APIs;
- it forgets to clear active selections and breaks context;
- it builds floating or intersecting parts because it fails to calculate `bounding_box` coordinates manually.

Instead, we write a clean, predictable `scene_helpers.py` module (250–400 lines), give the LLM **only the documentation for this DSL**, and allow only `math`, `random`, and `scene_helpers` functions (plus basic `bmesh` if strictly necessary).

### 6.2. Planned `scene_helpers.py` API

> [!TIP]
> Crucial coordinate principle inside `scene_helpers.py`: let the LLM work in natural meters while all alignment functions (`place_on_ground`, `place_on_top`, `align_to_side`) automatically compute world bounding boxes (`obj.bound_box` after `view_layer.update()`). This eliminates 80% of geometry bugs!

Below is the target API design to implement in `blender_runtime/scene_helpers.py`:

#### A. Initialization and Collections
- `reset_scene()` — removes all default objects (cube, camera, light) and purges orphaned `meshes`, `materials`, and `images`.
- `create_group(name: str)` — creates a collection to logically group parts (e.g., `"Walls"`, `"Roof"`, `"Windows"`).

#### B. Building Primitives and Low-Poly Presets
All functions return a wrapper object or `bpy.types.Object`, already named and optionally shaded with a material:
- `add_box(name, size=(1, 1, 1), location=(0, 0, 0), rotation_deg=(0, 0, 0), material=None, bevel_width=0.0)`
- `add_cylinder(name, radius=0.5, depth=1.0, segments=12, location=(0, 0, 0), rotation_deg=(0, 0, 0), material=None)`
- `add_cone(name, radius1=0.5, radius2=0.0, depth=1.0, segments=12, location=(0, 0, 0), material=None)`
- `add_sphere(name, radius=0.5, segments=12, rings=8, location=(0, 0, 0), material=None)`
- `add_gable_roof(name, width, length, height, overhang=0.15, thickness=0.08, material=None)` — ready-made gable roof with proper overhangs (the #1 thing LLMs get wrong in raw `bpy`!).
- `add_hip_roof(name, width, length, height, overhang=0.15, material=None)` — four-sided hip roof.
- `add_stairs(name, width, total_height, total_depth, steps=6, material=None)` — ready-made staircase with exact step geometry.
- `add_arch(name, width, height, depth, thickness=0.2, segments=8, material=None)` — arch for bridges, windows, and gates.
- `add_pipe_or_beam(name, points: list[tuple], radius=0.05, segments=6, material=None)` — pipe/branch/railing/cable along a polyline of points.
- `add_lowpoly_foliage(name, radius=1.0, detail=1, seed=42, flatten_z=0.8, material=None)` — stylized tree/bush canopy built from a jittered `icosphere`.
- `add_lowpoly_rock(name, size=(1, 1, 0.7), detail=2, roughness=0.3, seed=42, material=None)` — rock/boulder with flat facets (`flat shading`).

#### C. Smart Spatial Positioning (Killer Feature)
```python
def get_world_bbox(obj) -> tuple[Vector, Vector]:
    """Returns (min_xyz, max_xyz) of the object in world coordinates."""
    bpy.context.view_layer.update()
    corners = [obj.matrix_world @ Vector(corner) for corner in obj.bound_box]
    xs = [c.x for c in corners]
    ys = [c.y for c in corners]
    zs = [c.z for c in corners]
    return Vector((min(xs), min(ys), min(zs))), Vector((max(xs), max(ys), max(zs)))

def place_on_ground(obj, z_ground: float = 0.0):
    """Places the bottom face of the object flush on z_ground."""
    bmin, _ = get_world_bbox(obj)
    obj.location.z += (z_ground - bmin.z)

def place_on_top(obj, target_obj, offset_z: float = 0.0, align_xy: bool = True):
    """Places obj flush on top of target_obj with no gap or intersection."""
    t_min, t_max = get_world_bbox(target_obj)
    o_min, o_max = get_world_bbox(obj)
    if align_xy:
        t_center = (t_min + t_max) * 0.5
        o_center = (o_min + o_max) * 0.5
        obj.location.x += (t_center.x - o_center.x)
        obj.location.y += (t_center.y - o_center.y)
    obj.location.z += (t_max.z - o_min.z) + offset_z
```
Additional helpers in this group:
- `attach_to_side(obj, target_obj, side="front"|"back"|"left"|"right", inset=0.0, offset=(0, 0))` — attaches a door, window, headlight, or sign to the requested wall/face of a target object with a controlled inset (`inset=0.01` to avoid Z-fighting and gaps).
- `mirror_object(obj, axis="X", center=(0, 0, 0))` — creates a symmetrical copy (wheels, windows, shutters, pillars) with properly recalculated normal orientation.
- `array_linear(obj, count, step=(1.0, 0.0, 0.0))` — fences, railway ties, steps, colonnades.
- `array_radial(obj, count, radius, center=(0, 0, 0), align_to_center=True)` — round table legs, gear teeth, tower battlements.

#### D. Modifiers and Geometry Processing
- `apply_bevel(obj, width=0.02, segments=1)` — adds subtle edge bevels (dramatically improves low-poly visuals by catching edge highlights).
- `boolean_cut(target_obj, cutter_obj, remove_cutter=True)` — cuts openings (windows, doors, wells), immediately applies the modifier, deletes `cutter_obj`, and recalculates normals (`normals_make_consistent`).
- `set_shading(obj, smooth=False, auto_smooth_angle_deg=35.0)` — `flat` for crystals/low-poly, `smooth` with sharp edge splitting for cylinders/pipes.
- `decimate_if_needed(obj, max_tris)` — safety guard against exceeding the polygon budget.

#### E. Materials, UVs, and Export
- `make_material(name, color=(0.8, 0.8, 0.8, 1.0), roughness=0.7, metallic=0.0, texture_style=None, color_secondary=None)`
  - Supports both solid PBR colors (Level 1) and procedural templates (`"wood"`, `"brick"`, `"stone"`, `"roof_shingles"`, `"fabric"` — Level 2).
- `assign_material(obj, mat)` — assigns a material to an object (clearing empty slots).
- `finalize_and_export(output_dir: str, asset_name: str = "model", generate_textures: bool = False, merge_meshes: bool = False)`:
  1. Applies all modifiers and converts everything to Mesh.
  2. Applies Scale/Rotation (`bpy.ops.object.transform_apply(location=False, rotation=True, scale=True)`).
  3. Checks and repairs normals (`normals_make_consistent(inside=False)`).
  4. Centers the shared model pivot at `(0, 0, 0)` at the bottom of the overall bounding box (so the model stands cleanly at vertical `0`).
  5. Triangulates all meshes (`Triangulate` preserving normals/UVs).
  6. If a mesh lacks a `UVMap`, runs a fast `smart_project` unwrap (guaranteeing `TEXCOORD_0` is always present in glTF).
  7. If `generate_textures=True`, bakes procedural materials on CPU to `textures/*.png`, reconnects them as `Image Texture` nodes, and then exports.
  8. Exports `<output_dir>/model.gltf` (`export_format='GLTF_SEPARATE'`, `export_texture_dir='textures'`, `export_yup=True`, `export_apply=True`, `export_materials='EXPORT'`).
  9. Exports `<output_dir>/model.glb` from the same scene (`export_format='GLB'`, `export_yup=True`, `export_apply=True`).
  10. Saves statistics to `<output_dir>/.nixie/stats.json` (triangles, vertices, materials, final bbox).

---

## 7. Multi-Agent Pipeline, Prompts, and Chat Iterations

### 7.1. Four Stages of Building a Single Model

#### Stage 1: `Planner LLM` (JSON Blueprint)
**Why:** if you ask an LLM to write Python code right away, halfway through the script it forgets proportions and the roof ends up wider or narrower than the walls. First, a cheap LLM creates a compact engineering blueprint in JSON:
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

#### Stage 2: `Coder LLM` (Script Generation Using `scene_helpers`)
Receives:
- `coder_system.md` (rules, `scene_helpers.py` API, Blender 4.2 LTS version, sandbox restrictions);
- 2–3 relevant examples from `few_shot_examples/`;
- the JSON blueprint from Planner + the original user prompt.
Returns a clean Python script that **does not call** `finalize_and_export` itself (it is cleaner if `runner.py` always triggers export and preview rendering while the generated script only builds the scene).

#### Stage 3: `Execution + Auto-Fixer` (Up to 3 Attempts)
1. The script goes through `ast_sandbox.py`. If a forbidden construct is detected, the error message is sent back to `Fixer LLM`.
2. Headless Blender is executed. If the exit code is `!= 0`, the tail of `stderr` + the script itself are passed to `Fixer LLM` with a request to return the full fixed script.
3. Maximum of 3 attempts; if all fail, return an honest error and log to the user.

#### Stage 4: `VLM Visual Critic` (Optional for `quality=hero`)
1. `preview_render.py` renders 4 orthographic/perspective views of the model:
   - Front-3/4, Back-3/4, Left, Top-Iso
   - and stitches them via `Pillow` into a single `preview_grid.png` (e.g., `1024x1024`, 4 labeled quadrants).
2. A multimodal VLM inspects `preview_grid.png` + the original prompt and replies strictly in JSON:
```json
{
  "passed": false,
  "score": 6,
  "issues": [
    "The door is floating 0.3m above the foundation and does not reach the threshold.",
    "The right window is partially clipped into the roof."
  ],
  "fix_instructions": "Lower the door down to the top of the foundation (z=0.4) and shift the windows down by 0.2m."
}
```
3. If `passed == false` and `score < 8`, `Refiner LLM` receives the current script + `fix_instructions` and performs 1–2 refinement passes. This dramatically raises quality with zero human intervention!

### 7.2. Draft System Prompts

#### Draft `prompts/coder_system.md`
```markdown
You are a 3D Technical Artist writing Python scripts for Blender 4.2 LTS.
Your task is to build a detailed, well-proportioned 3D model strictly using the `scene_helpers` module.

RULES:
1. Use ONLY allowed imports: `import math`, `import random`, `import scene_helpers as sh`.
2. Do NOT import `os`, `sys`, `subprocess`, `pathlib`, `socket`, `urllib`, or `bpy` (whenever the task can be solved via `sh`). File system and network access are forbidden.
3. Always call `sh.reset_scene()` at the beginning of the script.
4. Do NOT call `sh.finalize_and_export()` — the runner wrapper handles export and preview rendering.
5. All parts must be logically connected! Do not guess Z coordinates manually when you can use `sh.place_on_ground(obj)`, `sh.place_on_top(upper, lower)`, and `sh.attach_to_side(...)`.
6. Avoid "a single primitive representing an entire object": add fine details (threshold, window frames, chimney, planks, rivets, `apply_bevel` chamfers) so the low-poly model looks like a polished game asset.
7. Verify scale: 1 unit = 1 meter. In Blender, the vertical axis is Z (the exporter converts the scene to Y-up for glTF).
8. Output ONLY one ```python ... ``` block with no extra commentary before or after.

`scene_helpers` API REFERENCE:
{{AUTO_GENERATED_API_DOCS}}
```

> [!TIP]
> Reliability trick: generate `{{AUTO_GENERATED_API_DOCS}}` automatically at app startup using `inspect.signature` and `__doc__` from the real `scene_helpers.py`. That way, the documentation in the prompt **never** drifts out of sync with the actual code!

#### Draft `prompts/critic_system.md`
```markdown
You are a strict Lead 3D Artist at a game studio. You are given 4 views of a generated 3D model (Front-3/4, Back-3/4, Side, Top-Iso) and the original user prompt.
Evaluate visual quality:
1. Do the silhouette and key elements match the prompt?
2. Is there any floating geometry?
3. Are there any severe intersections (Z-fighting, windows clipping into the roof, skewed proportions)?
4. Are colors/materials readable and are there enough small details?

Return strictly JSON with no markdown wrapper:
{"passed": bool, "score": int (1..10), "issues": [str], "fix_instructions": str}
Set passed=true only if score >= 8 and there are no severe alignment defects.
```

### 7.3. How Chat-Based Refinement Works (`Refiner`)

To support conversational editing in the engine's ImGui chat, `SQLite` stores a `sessions` table:
- `session_id` (UUID)
- `current_version` (int)
- `history` (list of chat messages)
- Plus a `versions` table: `(session_id, version, prompt, script_code, blueprint_json, asset_dir, glb_path, preview_path)`

When the user sends a new message in an existing session:
1. If classified (by a fast LLM or heuristic) as an **edit to the current model** (*"make the roof green"*, *"enlarge the windows"*, *"add a fence around the house"*), `refiner_system.md` is triggered:
   - Inputs: `current_script` (full working code of the previous version) + last 3–5 chat turns + new instruction.
   - The LLM returns an updated `script_v{N+1}.py`, keeping everything else intact.
2. If the user asks for a **new object** (*"now make a medieval well"*) or clicks "New Chat," a new asset folder / new session is created.
3. If an edit turns out poorly, the user can always roll back to `v{N-1}` with a single click (`POST /sessions/{id}/rollback/{version}`).

---

## 8. Security of Generated Code Execution (AST Sandbox)

An LLM can occasionally generate unsafe or buggy code (accidentally importing `os`, trying to write a file, starting an infinite loop, or creating a 5-million-polygon sphere that freezes the machine).

### 8.1. Static AST Validator Before Running Blender

Before passing any script to Blender, run it through `ast.parse()` in `src/nixie_ai/security/ast_sandbox.py`:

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

### 8.2. Execution Resource Limits
1. **Process timeout:** `subprocess.run(..., timeout=60)` (or `120` seconds if Cycles texture baking is enabled). If a process hangs (e.g., an infinite `while` loop inside the generated script), kill the process tree and send the error to `Fixer LLM`.
2. **Polygon circuit breaker in `scene_helpers.py`:** inside the helpers, check the total scene vertex count on every geometry addition or modifier; if it exceeds, say, `200_000` (for example, if the LLM wrote `array_linear(count=50000)` in a loop), raise `RuntimeError("Polygon safety limit exceeded")`.

---

## 9. Textures: 3 Levels of Evolution

Per the specification, textures are **not required for the initial MVP**, so we introduce them incrementally:

### Level 1 (MVP, Week 1): Pure PBR Materials Without Images
- Each model part receives a dedicated material with `baseColorFactor`, `roughnessFactor`, and `metallicFactor`.
- Examples: `WoodWalls`, `RedRoof`, `StoneFoundation`, `WindowGlass`.
- The model folder contains only `model.gltf`, `model.bin`, and `model.glb` (no `textures/`).
- *Pros:* instant execution, looks great for stylized / low-poly graphics, guaranteed to work even with the simplest shader.

### Level 2 (Week 3): Blender Procedural Materials + Baking to `textures/*.png`
- In `blender_runtime/procedural_materials.py`, pre-build a library of rich Blender node materials:
  - `wood_planks` (wood plank grain + subtle hue variation)
  - `brick_wall` (brickwork with mortar)
  - `cobblestone` (stone / cobble)
  - `roof_tiles` (shingles / roof tiles)
  - `grass_ground` / `rusty_metal`
- **Critical detail:** glTF 2.0 **does not understand** Blender procedural nodes (`ShaderNodeTexNoise`, `ShaderNodeTexBrick`) — exporting without baking will turn the model plain white/flat!
- Therefore, prior to export, `scene_helpers.py` runs **Diffuse Color Baking** via `CYCLES` CPU into a `1024x1024` image (or `512x512` to save memory), saves it to `textures/<mat_name>.png`, swaps the material node to `ShaderNodeTexImage`, and only then exports `.gltf` and `.glb`.
- As a result, the engine receives proper UV mapping (`TEXCOORD_0`) and real PNG files in `textures/`, matching the spec layout!

### Level 3 (Future): AI-Generated 2D Textures
- When unique hand-painted/detailed textures are needed (runes, tavern signs, paintings, patterned leather), call a fast Image API (Flux Schnell / SDXL) with `seamless tileable texture of ...`, save the image to `textures/`, and wire it into the material.

---

## 10. HTTP API Contract (FastAPI) for Pixel Engine ImGui Chat

The server runs locally on `http://127.0.0.1:8000` by default (configurable). All long-running operations run **asynchronously** so the C++ engine never freezes its render loop for 15–30 seconds waiting for a response.

### 10.1. Endpoints

| Method | URL | Purpose |
|---|---|---|
| `GET` | `/health` | Verifies the service is alive and Blender + `glTF-Validator` are found. |
| `POST` | `/sessions` | Creates a new chat session (optionally accepts `style_preset`, `output_root`). |
| `POST` | `/sessions/{session_id}/messages` | Submits a prompt (new model generation or refinement of the current one). Returns `202` + `job_id`. |
| `GET` | `/jobs/{job_id}` | Polls job progress and result (`queued` / `planning` / `coding` / `building` / `critiquing` / `validating` / `done` / `failed`). |
| `GET` | `/sessions/{session_id}/history` | Returns the chat message list and model versions for this session. |
| `POST` | `/sessions/{session_id}/rollback/{version}` | Rolls back to a previous model version in the chat and switches to its `.glb`/`.gltf`. |
| `GET` | `/models` | Catalog of all generated assets with paths, dimensions, and `preview.png` path (handy for showing thumbnails directly in the ImGui Content Browser). |

### 10.2. Sample JSON Requests and Responses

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

#### `GET /jobs/{job_id}` (in progress)
```json
{
  "job_id": "job_9f42c1a0",
  "status": "building",
  "step_label": "Assembling geometry in Blender...",
  "progress": 0.55,
  "attempt": 1
}
```

#### `GET /jobs/{job_id}` (completed — `status: "done"`)
```json
{
  "job_id": "job_9f42c1a0",
  "status": "done",
  "progress": 1.0,
  "version": 1,
  "assistant_reply": "Done! Created a low-poly wooden house with a red gable roof, chimney, and porch (642 triangles).",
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
> When your friend hooks this up from C++ (via `cpp-httplib` or `libcurl`), they should make HTTP requests inside a background `std::thread` and push the resulting `glb_path` back onto the main render thread via Pixel Engine's existing `EventSystem`!

---

## 11. Batch Generation ("Generate as Many Models as Possible")

Since you need to build an entire asset library for games/testing, complement the chat server with a powerful CLI mode right away:

```bash
# Single generation
uv run nixie-ai gen "low-poly medieval stone well with wooden bucket" --out GeneratedModels/well_001 --textures

# Batch generation from a prompt list (across 4 parallel Blender processes)
uv run nixie-ai batch scripts/batch_prompts_starter.txt --workers 4 --quality draft --variations 3 --out GeneratedModels/
```

### Key Features of Batch Runner (`src/nixie_ai/cli/batch_runner.py`)
1. **Parallelism across CPU cores:** while some models wait on LLM API responses (`asyncio`), ready scripts execute concurrently in a `ProcessPoolExecutor` pool of Blender processes. On an 8-core CPU in `draft` mode, you can realistically produce 15–30 models per minute.
2. **Variations (`--variations N`):** automatically injects modifiers per prompt (script `seed`, slightly varied proportions/species of trees, rocks, or houses) so a single `"low-poly pine tree"` prompt yields 5 distinct pine trees for a forest!
3. **Resume after failure:** if internet drops or API rate limits hit on model #120, rerunning skips already validated folders.
4. **Budget guard:** `--max-cost-usd 2.0` halts the batch before exceeding your token spending cap.
5. **Auto-generated local HTML gallery (`gallery_builder.py`):** once a batch finishes, the script builds `GeneratedModels/gallery.html` containing all `preview.png` thumbnails, triangle counts, validation status, and filter buttons — in 2 minutes you can visually weed out duds and pick the best models for the engine.

---

## 12. Future Development Ideas (Feature Backlog)

1. **Smart Hybrid Router (`BlenderProcedural` vs `ImageTo3D`):**
   - An input classifier decides: if the request is furniture, buildings, fences, vehicles, weapons, or simple trees/rocks, route through the fast free Blender pipeline; if the request is *"a realistic dragon"* or *"a knight character in intricate armor"*, route to the future `ImageTo3DBackend` (Hunyuan3D / TRELLIS / Meshy API).
2. **Full Scene / Level Generator (Scene Layout JSON):**
   - The user types: *"Generate a small forest clearing with a camp: campfire, tent, 5 pine trees, and rocks."*
   - Instead of one merged mesh, the module outputs a set of individual assets + `scene_layout.json` with transforms/rotations to populate entities directly inside Pixel Engine's `SceneSystem`!
3. **Local Database of Successful Scripts (RAG / Few-shot Memory):**
   - Every successful script that passes the VLM critic with score `>= 8` (or receives a thumbs-up in chat) is saved into a vector/text index. Before generating a new model for a similar prompt, `Coder LLM` retrieves the 2 closest reference scripts — quality scales exponentially with usage.
4. **Reusable Part Library (Kitbashing):**
   - A catalog of ready-made mini-modules (shuttered window, door handle, cart wheel, lantern, skull, barrel) that `scene_helpers.py` can import as sub-components into new models.
5. **Offline Mode with Local LLMs:**
   - Because everything goes through `litellm`, you can simply set `model: "ollama/qwen2.5-coder:14b"` to run the entire generator 100% offline.
6. **LOD Export (Level of Detail):**
   - Automatic generation of `model_lod0.glb` (full), `model_lod1.glb` (50% triangles via `Decimate`), and `model_lod2.glb` (20%) — super helpful once your friend adds large open levels to the engine.

---

## 13. Step-by-Step Roadmap (Phases 0–4)

### Phase 0: Recon and Environment Setup (1 Day)
- [ ] Create the base `Nixie-AI` repository structure and initialize Python 3.11+ with `uv init`.
- [ ] Install **Blender 4.2 LTS** and download the **Khronos `glTF-Validator`** binary.
- [ ] Write `scripts/smoke_test_blender.py`: creates a cube with a material in headless Blender, exports `.gltf` + `.bin` + `.glb`, and validates both files with `glTF-Validator`.
- **Definition of Done (DoD):** a single terminal command produces valid `model.gltf` and `model.glb`, both passing `glTF-Validator` with `0 errors`.

### Phase 1: `scene_helpers.py` and First CLI Generator (3–4 Days)
- [ ] Implement core `blender_runtime/scene_helpers.py` (reset, basic shapes, roof, `place_on_ground`, `place_on_top`, `attach_to_side`, `boolean_cut`, `make_material`, `finalize_and_export`).
- [ ] Implement `blender_runtime/preview_render.py` (4 Workbench CPU angles + `2x2` grid stitching in Pillow).
- [ ] Implement `src/nixie_ai/security/ast_sandbox.py` and cover with tests (`pytest`).
- [ ] Assemble the base orchestrator (`Coder` → `Sandbox` → `Blender` → `Auto-Fixer` → `Validator`) and `nixie-ai gen "..."` CLI command.
- [ ] Run the first 15 test prompts (including `Generate a low-poly wooden house with a red roof`) and inspect results in [gltf-viewer.donmccurdy.com](https://gltf-viewer.donmccurdy.com/).
- **DoD:** 80%+ of the 15 prompts build within 1–3 attempts without manual edits and render properly in an external viewer.

### Phase 2: Quality, Planner + VLM Critic, and Textures (4–5 Days)
- [ ] Add `Planner LLM` (JSON blueprint before writing code) and `few_shot_examples/` (4–5 reference scripts).
- [ ] Hook up `VLM Visual Critic` on `preview_grid.png` (defect-fixing refinement loop).
- [ ] Implement Level 2 textures (`procedural_materials.py` + Cycles CPU diffuse baking to `textures/*.png`).
- [ ] Implement geometry checks (`min_y == 0`, triangle-only validation, `TEXCOORD_0`, relative paths).
- **DoD:** models generated with `--textures` produce a proper `textures/*.png` folder, and the VLM critic reliably catches and fixes floating or intersecting geometry.

### Phase 3: FastAPI Server and Chat Editing (3–4 Days)
- [ ] Set up `SQLite` storage for sessions and script versions (`session_store.py`).
- [ ] Implement `/sessions`, `/messages` (`mode=generate|refine`), `/jobs/{id}`, `/rollback/{version}`, and `/models` endpoints.
- [ ] Test via Swagger UI (`/docs`) end-to-end: *create house → add chimney → repaint roof → roll back one step*.
- [ ] Package 5–10 diverse sample models (with and without textures) and hand them over to your friend along with the OpenAPI docs link to test the C++ importer and ImGui chat.
- **DoD:** HTTP API reliably serves iterative edits in the background, returns valid paths, and your friend's engine loads the test `.glb` / `.gltf` assets cleanly.

### Phase 4: Mass Generation and Polish (2–3 Days)
- [ ] Implement `nixie-ai batch` with `ProcessPoolExecutor`, variations, and token/cost tracking.
- [ ] Build `gallery_builder.py` to generate `gallery.html` with previews.
- [ ] Run a batch of 50–100 starter game prompts and populate `few_shot_examples` with the best outputs.
- **DoD:** a reproducible pipeline for rapidly churning out large batches of game-ready assets.

---

## 14. Troubleshooting & Gotchas Cheat Sheet

Keep this list handy so you don't waste hours debugging well-known Blender and glTF pitfalls:

1. **Z-up (Blender) vs. Y-up (glTF / OpenGL):**
   - Inside Blender scripts, up is **`+Z`**. During export, `export_yup=True` automatically rotates the model into `+Y` up.
   - *Gotcha:* if you forget `transform_apply(rotation=True, scale=True)` before exporting, non-uniform scales or parent hierarchies can skew axes and normals.
2. **Flipped normals after `Boolean` or negative `Scale`:**
   - The `Boolean` modifier and mirroring via `scale.x = -1` can invert polygon winding — in OpenGL with Backface Culling enabled, walls turn invisible!
   - *Fix:* inside `finalize_and_export` and `boolean_cut`, always call `bmesh.ops.recalc_face_normals(bm, faces=bm.faces)` (or `bpy.ops.mesh.normals_make_consistent(inside=False)`).
3. **API differences between Blender versions:**
   - Blender 4.0+ removed or renamed several `Principled BSDF` inputs (e.g., `Specular` became `Specular IOR Level`, `Subsurface` changed).
   - *Fix:* hard-pin **Blender 4.2 LTS**, state this explicitly in `coder_system.md`, and encapsulate material creation inside `scene_helpers.py` so the LLM never touches shader nodes directly.
4. **`EEVEE` crashing in headless mode:**
   - On servers and containers without X11/Wayland, EEVEE crashes when trying to initialize an OpenGL context.
   - *Fix:* use `BLENDER_WORKBENCH` or `CYCLES` (device=`CPU`) for `preview_render.py`, and strictly `CYCLES` (device=`CPU`) for texture baking.
5. **Absolute paths inside `model.gltf`:**
   - Saving a texture to `/tmp/wood.png` and exporting to `GeneratedModels/house_001/` causes the exporter to write broken relative paths like `../../tmp/wood.png`.
   - *Fix:* save `bpy.data.images[...].filepath_raw` directly into `<output_dir>/textures/wood.png` first (or use `export_texture_dir='textures'` from the proper working directory) and assert this in `geometry_checks.py`.
6. **Datablock leaks and slowdowns in long-lived processes:**
   - Reusing one persistent Blender process leaks `bpy.data.meshes` and `images` over time.
   - *Fix:* spawn a fresh `blender --background --factory-startup ...` process per generation (Blender startup takes only ~0.3–0.6s and guarantees 100% isolation).
7. **Blocking the C++ render thread during integration:**
   - Even though your server is async, your friend might accidentally call `httplib::Client::Post(...)` directly on the main ImGui loop, freezing the engine window for 15 seconds. Remind them upfront to use a background thread + 500 ms polling.
8. **Missing `TEXCOORD_0` breaking custom loaders:**
   - Many custom C++ glTF parsers expect every primitive to have `POSITION`, `NORMAL`, and `TEXCOORD_0`, crashing with `nullptr` or `out_of_range` if `TEXCOORD_0` is absent.
   - *Fix:* in `finalize_and_export`, always guarantee a UV layer exists (even when untextured) and keep `export_texcoords=True` enabled.
