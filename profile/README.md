<div align="center">

[![LightFeather — C++ / DirectX 11 game engine & tools](https://raw.githubusercontent.com/LightFeatherGame/.github/main/profile/banner.svg)](https://github.com/LightFeatherGame)

<br>

<p>
  <a href="https://github.com/orgs/LightFeatherGame/repositories"><img src="https://img.shields.io/badge/Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows"></a>
  <a href="https://github.com/orgs/LightFeatherGame/repositories"><img src="https://img.shields.io/badge/C%2B%2B17-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white" alt="C++17"></a>
  <a href="https://github.com/orgs/LightFeatherGame/repositories"><img src="https://img.shields.io/badge/DirectX_11-107C10?style=for-the-badge" alt="DirectX 11"></a>
  <a href="https://github.com/LightFeatherGame/lightfeather-engine/blob/main/LICENSE"><img src="https://img.shields.io/badge/MIT_License-2ea44f?style=for-the-badge" alt="MIT License"></a>
</p>

**Modular C++17 libraries for Windows games on DirectX 11**

<p>
  <a href="https://github.com/LightFeatherGame/lightfeather-engine"><b>Engine</b></a> ·
  <a href="https://github.com/LightFeatherGame/lightfeather-renderer">Renderer</a> ·
  <a href="https://github.com/LightFeatherGame/lightfeather-input">Input</a> ·
  <a href="https://github.com/LightFeatherGame/lightfeather-ui">UI</a> ·
  <a href="https://github.com/LightFeatherGame/lightfeather-data">Data</a> ·
  <a href="https://github.com/LightFeatherGame/lightfeather-math">Math</a> ·
  <a href="https://github.com/LightFeatherGame/lightfeather-pathfinding">Pathfinding</a>
</p>

</div>

## Libraries

| | Library | Purpose | Version |
|:--:|:--|:--|:--:|
| ⚙️ | [**lightfeather-engine**](https://github.com/LightFeatherGame/lightfeather-engine) | Win32 window, game loop, `IGame` interface, frame pacing | ![v1.1.0](https://img.shields.io/badge/1.1.0-30363d?style=flat-square) |
| 🎨 | [**lightfeather-renderer**](https://github.com/LightFeatherGame/lightfeather-renderer) | DX11 batched 2D/3D rendering, HDR bloom, FXAA, tonemap | ![v1.2.0](https://img.shields.io/badge/1.2.0-30363d?style=flat-square) |
| 🎮 | [**lightfeather-input**](https://github.com/LightFeatherGame/lightfeather-input) | Keyboard, mouse, XInput/DirectInput, bindings, chords, text input | ![v1.0.0](https://img.shields.io/badge/1.0.0-30363d?style=flat-square) |
| 🧩 | [**lightfeather-ui**](https://github.com/LightFeatherGame/lightfeather-ui) | Immediate-mode UI, built-in vector font, focus/navigation | ![v1.0.0](https://img.shields.io/badge/1.0.0-30363d?style=flat-square) |
| 💾 | [**lightfeather-data**](https://github.com/LightFeatherGame/lightfeather-data) | Typed key-value storage for configs/saves (`.dat` / `.cfg`, CRC32C) | ![v1.0.0](https://img.shields.io/badge/1.0.0-30363d?style=flat-square) |
| 📐 | [**lightfeather-math**](https://github.com/LightFeatherGame/lightfeather-math) | Vectors, matrices, rects, collision, deterministic-friendly RNG | ![v1.0.0](https://img.shields.io/badge/1.0.0-30363d?style=flat-square) |
| 🧭 | [**lightfeather-pathfinding**](https://github.com/LightFeatherGame/lightfeather-pathfinding) | Header-only A*/JPS/Dijkstra, flow fields, LOS string-pulling | ![v1.0.0](https://img.shields.io/badge/1.0.0-30363d?style=flat-square) |

## Architecture

```mermaid
flowchart TB
    Game["🎯  Your Game"]

    subgraph Core["Core"]
        Engine["Engine<br/><small>window · loop · frame pacing</small>"]
    end

    subgraph Systems["Systems"]
        direction LR
        Renderer["Renderer<br/><small>DX11 · 2D/3D · post FX</small>"]
        Input["Input<br/><small>keyboard · mouse · gamepad</small>"]
        UI["UI<br/><small>immediate-mode</small>"]
        Data["Data<br/><small>config · saves</small>"]
    end

    subgraph Foundation["Foundation"]
        direction LR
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

    classDef game fill:#2f81f7,stroke:#58a6ff,color:#ffffff,stroke-width:2px;
    classDef core fill:#1f6feb,stroke:#58a6ff,color:#ffffff,stroke-width:1px;
    classDef sys fill:#21262d,stroke:#388bfd,color:#e6edf3,stroke-width:1px;
    classDef base fill:#161b22,stroke:#30363d,color:#c9d1d9,stroke-width:1px;

    class Game game;
    class Engine core;
    class Renderer,Input,UI,Data sys;
    class Math,Path base;
```

## Built with LightFeather

| Project | Description |
|:--|:--|
| [**hunters-and-ducks**](https://github.com/LightFeatherGame/hunters-and-ducks) | 3D first-person duck hunting game |
| [**shadow-heist**](https://github.com/LightFeatherGame/shadow-heist) | Top-down stealth roguelike |
| [**forest_survival**](https://github.com/LightFeatherGame/forest_survival) | 3D forest survival game |

## Quick Start

```powershell
git clone --recurse-submodules https://github.com/LightFeatherGame/hunters-and-ducks.git
cd hunters-and-ducks
.\run.bat
```

<div align="center">
  <br>
  <img src="https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=c%2B%2B&logoColor=white" alt="C++17">
  <img src="https://img.shields.io/badge/DirectX_11-107C10?style=flat-square" alt="DirectX 11">
  <img src="https://img.shields.io/badge/Win32-0078D4?style=flat-square&logo=windows&logoColor=white" alt="Win32">
  <img src="https://img.shields.io/badge/MIT-2ea44f?style=flat-square" alt="MIT">
</div>
