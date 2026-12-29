<div align="center">

[![LightFeather — C++ / DirectX 11 game engine & tools](https://raw.githubusercontent.com/LightFeatherGame/.github/main/profile/banner.svg)](https://github.com/LightFeatherGame)

# LightFeather

**Lightweight, modular C++17 building blocks for Windows games.**

Small libraries you can read, compose, and ship — shaped by a real game, not just demos.

[![Platform](https://img.shields.io/badge/platform-Windows-0078D4?logo=windows&logoColor=white)](https://github.com/LightFeatherGame)
[![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=c%2B%2B&logoColor=white)](https://github.com/LightFeatherGame)
[![Graphics](https://img.shields.io/badge/graphics-DirectX%2011-107C10?logoColor=white)](https://github.com/LightFeatherGame)
[![License](https://img.shields.io/badge/license-MIT-2ea44f)](https://github.com/LightFeatherGame/lightfeather-engine/blob/main/LICENSE)

</div>

---

## What is LightFeather?

LightFeather is a focused C++ / DirectX 11 stack for building games on Windows. The goal is simple: **keep the core understandable, keep dependencies explicit, and make real-time graphics, input, and UI code pleasant to work with.**

Each piece is a small library with a clear responsibility. Use the whole stack together, or pick the parts you need.

## The Stack

| Project | What it does | Version |
|---|---|---|
| [**lightfeather-engine**](https://github.com/LightFeatherGame/lightfeather-engine) | Core engine: Win32 window, game loop, `IGame` interface, low-latency frame pacing. | `v1.1.0` |
| [**lightfeather-renderer**](https://github.com/LightFeatherGame/lightfeather-renderer) | DirectX 11 renderer: batched 2D, indexed 3D meshes, HDR bloom / FXAA / tonemap post-processing. | `v1.2.0` |
| [**lightfeather-input**](https://github.com/LightFeatherGame/lightfeather-input) | Keyboard, mouse, XInput/DirectInput gamepad, action bindings, contexts, chords, text input. | `v1.0.0` |
| [**lightfeather-ui**](https://github.com/LightFeatherGame/lightfeather-ui) | Immediate-mode UI with a built-in vector font, focus/navigation, and renderer/input backends. | `v1.0.0` |
| [**lightfeather-data**](https://github.com/LightFeatherGame/lightfeather-data) | Typed key-value store for configs/saves: arena + CRC32C, binary (`.dat`) and text (`.cfg`) formats. | `v1.0.0` |
| [**lightfeather-math**](https://github.com/LightFeatherGame/lightfeather-math) | Vectors, matrices, rects, collision helpers, and deterministic-friendly RNG utilities. | `v1.0.0` |
| [**lightfeather-pathfinding**](https://github.com/LightFeatherGame/lightfeather-pathfinding) | Header-only pathfinding: A* / JPS / Dijkstra / flow fields / LOS string-pulling. | `v1.0.0` |

## Built with LightFeather

| Project | Description |
|---|---|
| [**hunters-and-ducks**](https://github.com/LightFeatherGame/hunters-and-ducks) | 3D first-person duck hunting game — the reference game built on the full LightFeather stack. |
| [**shadow-heist**](https://github.com/LightFeatherGame/shadow-heist) | Top-down stealth roguelike built on LightFeather Engine. |
| [**forest_survival**](https://github.com/LightFeatherGame/forest_survival) | Forest Survival 3D — standalone LightFeather game. |

## Architecture

```mermaid
flowchart TD
    Game["Your game<br/><small>game logic · scenes · UI</small>"]

    Engine["lightfeather-engine<br/><small>window · loop · frame pacing</small>"]
    Renderer["lightfeather-renderer<br/><small>DX11 · 2D/3D · post FX</small>"]
    Input["lightfeather-input<br/><small>keyboard · mouse · gamepad</small>"]
    UI["lightfeather-ui<br/><small>immediate-mode widgets</small>"]
    Data["lightfeather-data<br/><small>config · saves</small>"]
    Path["lightfeather-pathfinding<br/><small>A* · JPS · flow fields</small>"]
    Math["lightfeather-math<br/><small>math primitives</small>"]

    Game --> Engine
    Game --> Path
    Engine --> Renderer
    Engine --> Input
    Engine --> UI
    Engine --> Data
    Engine --> Math
    Renderer --> Math
    Input --> Math
    UI --> Renderer
    UI --> Input
```

## Design Principles

- **Modular.** Each library has a small surface area and can be used on its own.
- **Readable C++.** C++17, named constants, straightforward data flow — no magic.
- **Windows-native.** Win32 + DirectX 11, with DirectWrite / XInput / DirectInput where it makes sense.
- **Practical performance.** Batched rendering, waitable swap chain / low-latency present mode, lightweight data formats.
- **Game-first.** APIs are shaped by a real shipping game, not just isolated demos.

## Quick Start

The fastest way to see the stack in action is the reference game:

```powershell
git clone --recurse-submodules https://github.com/LightFeatherGame/hunters-and-ducks.git
cd hunters-and-ducks
.\run.bat
```

> Most repositories are C++17 / DirectX 11 Windows projects. See each repo's README for build details and CMake options.

## Explore the Repositories

<div align="center">

[Browse all repositories →](https://github.com/orgs/LightFeatherGame/repositories)

</div>

---

<div align="center">
<sub>LightFeather · C++17 · DirectX 11 · Windows · MIT</sub>
</div>
