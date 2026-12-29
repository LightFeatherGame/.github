<div align="center">

[![LightFeather — C++ / DirectX 11 game engine & tools](https://raw.githubusercontent.com/LightFeatherGame/.github/main/profile/banner.svg)](https://github.com/LightFeatherGame)

<br>

**Modular C++17 libraries for Windows games on DirectX 11.**

<p>
  <a href="https://github.com/orgs/LightFeatherGame/repositories"><img src="https://img.shields.io/badge/Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows"></a>
  <a href="https://github.com/orgs/LightFeatherGame/repositories"><img src="https://img.shields.io/badge/C%2B%2B17-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white" alt="C++17"></a>
  <a href="https://github.com/orgs/LightFeatherGame/repositories"><img src="https://img.shields.io/badge/DirectX_11-107C10?style=for-the-badge" alt="DirectX 11"></a>
  <a href="https://github.com/LightFeatherGame/lightfeather-engine/blob/main/LICENSE"><img src="https://img.shields.io/badge/MIT-2ea44f?style=for-the-badge" alt="MIT License"></a>
</p>

<p>
  <a href="https://github.com/LightFeatherGame/lightfeather-engine">Engine</a> •
  <a href="https://github.com/LightFeatherGame/lightfeather-renderer">Renderer</a> •
  <a href="https://github.com/LightFeatherGame/lightfeather-input">Input</a> •
  <a href="https://github.com/LightFeatherGame/lightfeather-ui">UI</a> •
  <a href="https://github.com/LightFeatherGame/lightfeather-data">Data</a> •
  <a href="https://github.com/LightFeatherGame/lightfeather-math">Math</a> •
  <a href="https://github.com/LightFeatherGame/lightfeather-pathfinding">Pathfinding</a>
</p>

</div>

<br>

## Libraries

| | Library | Purpose | Version |
|:--:|:--|:--|:--:|
| ⚙️ | [**lightfeather-engine**](https://github.com/LightFeatherGame/lightfeather-engine) | Win32 window, game loop, `IGame` interface, frame pacing | `1.1.0` |
| 🎨 | [**lightfeather-renderer**](https://github.com/LightFeatherGame/lightfeather-renderer) | DX11 batched 2D/3D rendering, HDR bloom, FXAA, tonemap | `1.2.0` |
| 🎮 | [**lightfeather-input**](https://github.com/LightFeatherGame/lightfeather-input) | Keyboard, mouse, XInput/DirectInput, bindings, chords, text input | `1.0.0` |
| 🧩 | [**lightfeather-ui**](https://github.com/LightFeatherGame/lightfeather-ui) | Immediate-mode UI, built-in vector font, focus/navigation | `1.0.0` |
| 💾 | [**lightfeather-data**](https://github.com/LightFeatherGame/lightfeather-data) | Typed key-value storage for configs/saves (`.dat` / `.cfg`, CRC32C) | `1.0.0` |
| 📐 | [**lightfeather-math**](https://github.com/LightFeatherGame/lightfeather-math) | Vectors, matrices, rects, collision, deterministic-friendly RNG | `1.0.0` |
| 🧭 | [**lightfeather-pathfinding**](https://github.com/LightFeatherGame/lightfeather-pathfinding) | Header-only A*/JPS/Dijkstra, flow fields, LOS string-pulling | `1.0.0` |

## Built with LightFeather

| Project | Description |
|:--|:--|
| [**hunters-and-ducks**](https://github.com/LightFeatherGame/hunters-and-ducks) | 3D first-person duck hunting game |
| [**shadow-heist**](https://github.com/LightFeatherGame/shadow-heist) | Top-down stealth roguelike |
| [**forest_survival**](https://github.com/LightFeatherGame/forest_survival) | 3D forest survival game |

## Architecture

```mermaid
flowchart LR
    Game["🎯 Game"]

    subgraph Stack["LightFeather"]
        direction TB
        Engine["Engine<br/><small>window · loop · pacing</small>"]
        Renderer["Renderer<br/><small>DX11 · 2D/3D · post FX</small>"]
        Input["Input<br/><small>keyboard · mouse · gamepad</small>"]
        UI["UI<br/><small>immediate-mode</small>"]
        Data["Data<br/><small>config · saves</small>"]
        Math["Math<br/><small>vectors · matrices · RNG</small>"]
        Path["Pathfinding<br/><small>A* · JPS · flow fields</small>"]
    end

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

    classDef game fill:#2f81f7,stroke:#1f6feb,color:#ffffff,stroke-width:1px;
    classDef core fill:#1f6feb,stroke:#388bfd,color:#ffffff,stroke-width:1px;
    classDef mod fill:#21262d,stroke:#58a6ff,color:#e6edf3,stroke-width:1px;

    class Game game;
    class Engine core;
    class Renderer,Input,UI,Data,Math,Path mod;
```

## Quick Start

```powershell
git clone --recurse-submodules https://github.com/LightFeatherGame/hunters-and-ducks.git
cd hunters-and-ducks
.\run.bat
```

<div align="center">
  <br>
  <sub><b>C++17</b> · <b>DirectX 11</b> · <b>Win32</b> · <b>MIT</b></sub>
</div>
