<div align="center">

[![LightFeather — C++ / DirectX 11 game engine & tools](https://raw.githubusercontent.com/LightFeatherGame/.github/main/profile/banner.svg)](https://github.com/LightFeatherGame)

# LightFeather

Modular C++17 libraries for building Windows games with DirectX 11.

[![Platform](https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white)](https://github.com/orgs/LightFeatherGame/repositories)
[![C++17](https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)](https://github.com/orgs/LightFeatherGame/repositories)
[![DirectX 11](https://img.shields.io/badge/DirectX_11-107C10?style=flat-square&logoColor=white)](https://github.com/orgs/LightFeatherGame/repositories)
[![License](https://img.shields.io/badge/License-MIT-2ea44f?style=flat-square)](https://github.com/LightFeatherGame/lightfeather-engine/blob/main/LICENSE)

[Engine](https://github.com/LightFeatherGame/lightfeather-engine) · [Renderer](https://github.com/LightFeatherGame/lightfeather-renderer) · [Input](https://github.com/LightFeatherGame/lightfeather-input) · [UI](https://github.com/LightFeatherGame/lightfeather-ui) · [Data](https://github.com/LightFeatherGame/lightfeather-data) · [Math](https://github.com/LightFeatherGame/lightfeather-math) · [Pathfinding](https://github.com/LightFeatherGame/lightfeather-pathfinding)

</div>

## Libraries

| Library | Purpose | Version |
|:--|:--|:--:|
| [**lightfeather-engine**](https://github.com/LightFeatherGame/lightfeather-engine) | Win32 window, game loop, `IGame` interface, frame pacing | `1.1.0` |
| [**lightfeather-renderer**](https://github.com/LightFeatherGame/lightfeather-renderer) | DX11 batched 2D/3D rendering, HDR bloom, FXAA, tonemap | `1.2.0` |
| [**lightfeather-input**](https://github.com/LightFeatherGame/lightfeather-input) | Keyboard, mouse, XInput/DirectInput, bindings, chords, text input | `1.0.0` |
| [**lightfeather-ui**](https://github.com/LightFeatherGame/lightfeather-ui) | Immediate-mode UI, built-in vector font, focus/navigation | `1.0.0` |
| [**lightfeather-data**](https://github.com/LightFeatherGame/lightfeather-data) | Typed key-value storage for configs/saves (`.dat` / `.cfg`, CRC32C) | `1.0.0` |
| [**lightfeather-math**](https://github.com/LightFeatherGame/lightfeather-math) | Vectors, matrices, rects, collision, deterministic-friendly RNG | `1.0.0` |
| [**lightfeather-pathfinding**](https://github.com/LightFeatherGame/lightfeather-pathfinding) | Header-only A*/JPS/Dijkstra, flow fields, LOS string-pulling | `1.0.0` |

## Games

| Project | Description |
|:--|:--|
| [**hunters-and-ducks**](https://github.com/LightFeatherGame/hunters-and-ducks) | 3D first-person duck hunting game built on the full LightFeather stack |
| [**shadow-heist**](https://github.com/LightFeatherGame/shadow-heist) | Top-down stealth roguelike |
| [**forest_survival**](https://github.com/LightFeatherGame/forest_survival) | 3D forest survival game |

## Architecture

```mermaid
flowchart LR
    Game["Game"]

    subgraph Stack["LightFeather"]
        Engine["engine<br/><sub>window · loop · pacing</sub>"]
        Renderer["renderer<br/><sub>DX11 · 2D/3D · post FX</sub>"]
        Input["input<br/><sub>keyboard · mouse · gamepad</sub>"]
        UI["ui<br/><sub>immediate-mode</sub>"]
        Data["data<br/><sub>config · saves</sub>"]
        Math["math<br/><sub>vectors · matrices · RNG</sub>"]
        Path["pathfinding<br/><sub>A* · JPS · flow fields</sub>"]
    end

    Game --> Engine
    Game --> Path
    Engine --> Renderer
    Engine --> Input
    Engine --> UI
    Engine --> Data
    Renderer --> Math
    Input --> Math
    Engine --> Math
    UI --> Renderer
    UI --> Input
```

## Quick Start

```powershell
git clone --recurse-submodules https://github.com/LightFeatherGame/hunters-and-ducks.git
cd hunters-and-ducks
.\run.bat
```

<div align="center">
<sub>C++17 · DirectX 11 · Win32 · MIT</sub>
</div>
