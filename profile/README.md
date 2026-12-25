<div align="center">
  <img src="./banner.svg" alt="LightFeather — C++ / DirectX 11 game engine & tools" width="100%" />
</div>

<br/>

<div align="center">

**Lightweight, modular C++17 / DirectX 11 building blocks for games.**  
Small libraries you can read, compose, and ship.

</div>

<br/>

## What is LightFeather

LightFeather is a set of focused C++ libraries and a small game engine built around a simple idea: keep the core understandable, keep dependencies explicit, and make real-time graphics/input/UI code pleasant to work with on Windows.

The flagship sample is **[Hunters and Ducks](https://github.com/LightFeatherGame/hunters-and-ducks)** — a 3D first-person duck hunting game built entirely on the LightFeather stack.

## Projects

| Project | Description | Version |
|---|---|---|
| [**lightfeather-engine**](https://github.com/LightFeatherGame/lightfeather-engine) | Core engine: Win32 window, game loop, `IGame` interface, low-latency frame pacing. | `1.1.0` |
| [**lightfeather-renderer**](https://github.com/LightFeatherGame/lightfeather-renderer) | DirectX 11 renderer: batched 2D, indexed 3D meshes, HDR bloom / FXAA / tonemap post-processing. | `1.2.0` |
| [**lightfeather-input**](https://github.com/LightFeatherGame/lightfeather-input) | Keyboard, mouse, XInput/DirectInput gamepad, action bindings, contexts, chords, text input. | `1.0.0` |
| [**lightfeather-ui**](https://github.com/LightFeatherGame/lightfeather-ui) | Immediate-mode UI with a built-in vector font, focus/navigation, and renderer/input backends. | `1.0.0` |
| [**lightfeather-data**](https://github.com/LightFeatherGame/lightfeather-data) | Typed key-value store for configs/saves: arena + CRC32C, binary (`.dat`) and text (`.cfg`) formats. | `1.0.0` |
| [**lightfeather-math**](https://github.com/LightFeatherGame/lightfeather-math) | Vectors, matrices, rects, collision helpers, and deterministic-friendly RNG utilities. | `1.0.0` |
| [**hunters-and-ducks**](https://github.com/LightFeatherGame/hunters-and-ducks) | 3D first-person duck hunting game (the reference game built on LightFeather Engine). | `1.0.0` |

## Architecture

```mermaid
flowchart TD
    Game["Hunters and Ducks<br/><small>game logic · scenes · UI</small>"]
    Engine["lightfeather-engine<br/><small>window · loop · frame pacing</small>"]
    Renderer["lightfeather-renderer<br/><small>DX11 · 2D/3D · post FX</small>"]
    Input["lightfeather-input<br/><small>keyboard · mouse · gamepad</small>"]
    UI["lightfeather-ui<br/><small>immediate-mode widgets</small>"]
    Data["lightfeather-data<br/><small>config · saves</small>"]
    Math["lightfeather-math<br/><small>math primitives</small>"]

    Game --> Engine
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

## Design notes

- **Modular.** Each library has a small surface area and can be used on its own.
- **Readable C++.** C++17, named constants, straightforward data flow.
- **Windows-native.** Win32 + DirectX 11 + DirectWrite/XInput/DirectInput where it makes sense.
- **Practical performance.** Batched rendering, waitable swap chain / low-latency present mode, lightweight data formats.
- **Game-first.** APIs are shaped by a real game, not just demos.

## Build

The libraries and the engine are built with CMake (MinGW/Clang on Windows). The reference game also includes a fast Clang build script:

```powershell
git clone --recurse-submodules https://github.com/LightFeatherGame/hunters-and-ducks.git
cd hunters-and-ducks
.\run.bat
```

> Most repositories are C++/DirectX 11 Windows projects. See each repo README for build details.

<div align="center">
  <sub>LightFeather · C++17 · DirectX 11 · Windows</sub>
</div>
