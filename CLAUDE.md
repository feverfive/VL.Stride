# CLAUDE.md — VL.Stride

## Project Overview

VL.Stride is a bridge package that integrates the [Stride 3D game engine](https://stride3d.net) with [vvvv gamma](https://visualprogramming.net) (also called VL), a visual live-programming environment for .NET. It exposes Stride's 3D rendering, physics, audio, and shader pipeline as **nodes** in the VL visual patching environment.

The repo also contains a legacy `packages-xenko/` directory for Xenko (Stride's predecessor), which is now unmaintained.

---

## Repository Structure

```
VL.Stride/
├── packages/                   # Active Stride packages (main development target)
│   ├── VL.Stride.sln           # Visual Studio solution
│   ├── Directory.Build.props   # Shared MSBuild properties (versions, NuGet output, etc.)
│   ├── Directory.Build.targets # Shared MSBuild targets
│   ├── VL.Stride.Runtime/      # Core cross-platform runtime library (primary package)
│   ├── VL.Stride.Windows/      # Windows-specific features (Spout, asset loading)
│   ├── VL.Stride.Integration/  # Integrates VL into existing Stride games
│   ├── VL.Stride.DefaultAssets/# Default 3D assets (Stride .sdpkg)
│   ├── VL.Stride/              # Meta-package / thin initialization wrapper
│   ├── VL.Stride.Tests/        # NUnit test project
│   ├── StrideLiveEditor/       # Git submodule (tebjan/XenkoLiveEditor)
│   └── TestGame/               # Test game for manual integration testing
├── packages-xenko/             # Legacy Xenko packages (unmaintained)
├── packages-build/             # NuGet output directory (gitignored .nupkg files)
├── xenko/doc/                  # Legacy documentation (partially outdated)
├── NuGet.config                # NuGet source feeds
├── .gitmodules                 # Submodule declarations
└── README.md                   # Contributor quickstart
```

---

## Technology Stack

| Area | Technology |
|---|---|
| Language | C# 8.0 |
| Target Framework | .NET Framework 4.7.2 (`net472`) |
| 3D Engine | Stride 4.0.1.1428 |
| VL/vvvv version | 2021.4.11 |
| Build system | MSBuild / Visual Studio |
| Package manager | NuGet |
| Test framework | NUnit |
| Shader language | SDSL (Stride Domain Shader Language) |

---

## Solution Projects

### `VL.Stride.Runtime` (`packages/VL.Stride.Runtime/`)
The core cross-platform package. Contains:
- All VL node registrations (via `Initialization.cs`)
- C# source for every node category
- Stride shader files (`.sdsl`) and auto-generated C# wrappers (`.sdsl.cs`)
- Help patches (`.vl`) organized by category under `help/`

**Source subdirectories:**
```
src/
├── _NodeFactory_/    # VL node factory infrastructure (StrideNodeDesc, CustomNode, Pins)
├── Assets/           # Asset system integration
├── Audio/            # Audio nodes
├── Core/             # Utilities, IO, object debugger
├── Effects/          # Shader effects (TextureFX, ShaderFX, ComputeFX, DrawFX)
│   ├── HappyLibs/    # Reusable SDSL math libraries
│   ├── ShaderFX/     # ShaderFX graph effects
│   ├── TextureFX/    # Texture effect pipeline
│   └── ComputeFX/    # Compute shader effects
├── Engine/           # Entity/Scene graph, Physics, Audio, VR nodes
├── Games/            # VLGame class and game-level abstractions
├── Graphics/         # Low-level graphics API (buffers, textures, pipeline state)
├── Input/            # Input handling
├── Rendering/        # Materials, lights, compositing, renderers, models
├── Resources/        # Resource management helpers
├── Scripts/          # Stride script components
├── Shaders/          # Shader C# code (ShaderFX, FieldTrip SDF/VF utilities)
└── Utils/            # General utility nodes
```

### `VL.Stride.Windows` (`packages/VL.Stride.Windows/`)
Windows-only extensions:
- Spout texture sharing (sender/receiver)
- Asset builder service and runtime database
- Windows-specific rendering (SkiaRenderer)
- Help patches for Windows-specific features

### `VL.Stride.Integration` (`packages/VL.Stride.Integration/`)
Allows embedding VL into an existing Stride game (not the other way around):
- `GameExtensions.AttachVL()` — attaches a VL session to a running Stride `Game`
- `VLScript` — Stride script component that drives the VL runtime per frame

### `VL.Stride` (`packages/VL.Stride/`)
Thin meta-package. Contains only `Initialization.cs` and depends on `VL.Stride.Runtime`.

### `VL.Stride.Tests` (`packages/VL.Stride.Tests/`)
NUnit test project that validates VL patches compile without errors ("red nodes"). Uses `VLSession` to compile all `.vl` files.

---

## Build System

### MSBuild Configuration (`Directory.Build.props`)

Key properties defined centrally:
- `VLVersion` — vvvv/VL version to use (auto-downloaded if not installed)
- `VLBuildId` — TeamCity build ID for downloading VL
- `StrideVersion` — Stride NuGet version
- `VVVV_BinPath` — path to the vvvv binary (defaults to `bin/vvvv_gamma_<version>/`)
- `PackageOutputPath` — NuGet output → `packages-build/`
- `InPrivateRepo` — auto-detected; `true` when sibling `VL.Core/` directory exists (enables project references instead of NuGet references)

### Build Configurations

| Configuration | Purpose |
|---|---|
| `Debug` | Development with debugging. Requires DirectX Graphics Diagnostic tools installed. |
| `Release` | Standard build for testing and development. Use this for normal work. |
| `Packages` | Produces NuGet `.nupkg` files into `packages-build/`. |

### Building

1. Open `packages/VL.Stride.sln` in Visual Studio 2019+
2. Switch to `Release` configuration
3. Set `VL.Stride` as startup project
4. Press `Ctrl+F5` to build and run vvvv (VL.Stride is auto-registered as a source package)

The build process downloads the required vvvv gamma version automatically if not present.

To override the vvvv installation path, set `VVVV_BinPath` in `packages/Directory.Build.props`.

### NuGet Sources (`NuGet.config`)

- `nugetizer3000` — AppVeyor CI feed
- `msbuildtasks` — MyGet loresoft feed
- `vvvv-public-feed` — vvvv TeamCity feed
- `local-packages` — `./packages-build/` (local output)

---

## VL Node System — Key Patterns

The central concept is exposing C# types as **nodes** in the VL visual programming environment. There are two main patterns:

### 1. `StrideNodeDesc<T>` — Reflection-based nodes

Auto-generates VL nodes from Stride types by reflecting over their properties. Use when a Stride type has `[DataMember]`, `[Display]`, or similar attributes.

```csharp
// StrideNodeDesc<T> uses reflection to find Stride DataMember properties
// and creates pins automatically. CopyOnWrite = true by default.
```

### 2. `CustomNodeDesc<T>` / `CustomNode<T>` — Manual nodes

Explicitly define pins and their behavior. Used for nodes with complex lifecycle management (resources, subscriptions, etc.).

```csharp
yield return new CustomNodeDesc<MyType>(factory,
    ctor: nodeContext => (new MyType(), () => /* dispose */),
    name: "MyNode",
    category: "Stride.MyCategory",
    copyOnWrite: false)
    .AddCachedInput("InputName", x => x.Property, (x, v) => x.Property = v)
    .AddOutput("Output", x => x.GetResult());
```

### Node Registration

All node factories are registered in `VL.Stride.Runtime/src/Initialization.cs` via `RegisterStaticNodeFactory()`. New node categories must be added there.

The `[assembly: AssemblyInitializer]` attribute causes VL to call `Initialization.RegisterServices()` on load.

### Node Categories

Nodes appear in vvvv under these category paths:
- `Stride.Engine` — entity/scene/physics/VR nodes
- `Stride.Graphics` — low-level graphics API
- `Stride.Graphics.Advanced` — pipeline state, input elements
- `Stride.Rendering` — materials, lights, compositing
- `Stride.Rendering.EffectShaders` — ShaderFX, TextureFX, ComputeFX nodes

---

## Shader System

### SDSL (Stride Shader Language)

Stride uses its own shader language (SDSL) which compiles to HLSL/GLSL. Shader files have the `.sdsl` extension. The Stride tooling auto-generates C# proxy classes (`.sdsl.cs`) for each shader.

**Do not manually edit `.sdsl.cs` files** — they are auto-generated from `.sdsl` files.

### ShaderFX

ShaderFX is a graph-based shader composition system. Each node is a composable shader mixin. Key classes:
- `ShaderFXEffect` / `ShaderFXGraphEffect` — drives shader graph evaluation
- `ComputeFXEffect` — compute shader variant
- `TextureFXEffect` — texture processing pipeline

### FieldTrip (SDF/VF utilities)

The `Effects/ShaderFX/FieldTrip/` directory contains SDSL building blocks for:
- Scalar fields 2D/3D (`SF2D`, `SDF3D`) — signed distance functions
- Vector fields 3D (`VF3D`) — vector field operations
- Raymarching (including matcap shading)

---

## Help Patches

Help patches (`.vl` files) live under `help/` directories within each package. Naming conventions:

| Prefix | Purpose |
|---|---|
| `HowTo ...` | Step-by-step tutorial for a specific task |
| `Example ...` | Runnable demo of a feature or effect |
| `Explanation ...` | Conceptual overview / educational patch |
| `Reference Overview ...` | Reference listing of available nodes |

Known problematic patches (skipped in tests due to GPU requirements):
- `HowTo Write a Shader.vl`
- `HowTo Create a Custom ShaderFX Node.vl`
- `HowTo Read Pixels of a Texture.vl`
- `HowTo Write into a VertexBuffer in a Compute Shader.vl`
- `Example GPU Particle System with Mesh.vl`
- `Example Compute Shader Instancing with Oversampling.vl`

---

## Testing

Tests live in `packages/VL.Stride.Tests/src/`. The test framework:
- Uses `NUnit`
- Creates a `VLSession` and compiles all `.vl` patch files
- Checks that no patch has compile-time errors ("red nodes" in vvvv)

**Running tests** requires:
1. A configured vvvv/VL installation (or sibling repository setup)
2. `Packs` array in `PatchTests.cs` pointing to a vvvv pack folder (currently commented out — must be configured locally)

Currently only compile-time validation is performed; runtime test execution is not yet supported.

---

## Git Conventions

### Setup Requirements

- **git-lfs** is required (binary assets tracked via LFS): `git lfs install && git lfs pull`
- Clone into a path **without spaces**
- Initialize submodules: `git submodule update --init`

### Workflow

- Follow [GitHub Flow](https://guides.github.com/introduction/flow/): feature branches + pull requests
- Open pull requests early to share work in progress
- The repo targets the `preview/2021.4` and `master` branches

### Ignored Paths

```
bin/               # vvvv downloads and binaries
obj/               # MSBuild intermediate output
packages-build/    # NuGet package output (*.nupkg tracked; content not)
.vs/               # Visual Studio IDE files
Cache/             # Stride content caches
.vl/               # VL session data
db/                # Asset database
```

---

## Key Files at a Glance

| File | Purpose |
|---|---|
| `packages/VL.Stride.sln` | Main Visual Studio solution |
| `packages/Directory.Build.props` | Central build properties (versions, paths) |
| `packages/VL.Stride.Runtime/src/Initialization.cs` | VL node factory registration entry point |
| `packages/VL.Stride.Runtime/src/_NodeFactory_/StrideNodeDesc.cs` | Reflection-based node descriptor |
| `packages/VL.Stride.Runtime/src/_NodeFactory_/CustomNode.cs` | Manual node descriptor builder |
| `packages/VL.Stride.Integration/src/GameExtensions.cs` | `AttachVL()` — embeds VL into a Stride game |
| `packages/VL.Stride.Tests/src/PatchTests.cs` | NUnit tests for patch compilation |
| `NuGet.config` | NuGet feed sources |

---

## Development Tips for AI Assistants

1. **Don't edit `.sdsl.cs` files** — they are auto-generated from `.sdsl` shader files.
2. **Node registration**: When adding new node factories, register them in `packages/VL.Stride.Runtime/src/Initialization.cs` inside `RegisterNodeFactories()`.
3. **Adding nodes**: Prefer `StrideNodeDesc<T>` for plain Stride data types; use `CustomNodeDesc<T>` for nodes with lifecycle/resources.
4. **Private vs public repo**: The `InPrivateRepo` flag in `Directory.Build.props` switches between project references (private) and NuGet references (public). Do not hard-code paths that assume one mode.
5. **Target framework is net472** — avoid APIs unavailable in .NET Framework 4.7.2.
6. **C# 8.0** language features are supported (nullable reference types, switch expressions, etc.) but be mindful of net472 runtime limitations.
7. **Help patches** are `.vl` files (binary/XML format for vvvv) — do not attempt to edit them as plain text; they are managed by vvvv gamma's visual editor.
8. **Tests validate VL patches**, not C# unit tests in the traditional sense. Adding C# logic to test files is secondary; the primary test is patch compilation.
9. **Unsafe code is allowed** (`AllowUnsafeBlocks=true`) in VL.Stride.Runtime — used for native interop with graphics APIs.
10. **Windows-only features** must live in `VL.Stride.Windows`, not `VL.Stride.Runtime` (which must remain cross-platform).
