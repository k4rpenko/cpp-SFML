# cpp-SFML

[![Last commit](https://img.shields.io/github/last-commit/k4rpenko/cpp-SFML?logo=github)](https://github.com/k4rpenko/cpp-SFML/commits/main)
![Platform](https://img.shields.io/badge/platform-Windows%20%28Visual%20Studio%29-0078D6)

![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
![SFML 2](https://img.shields.io/badge/SFML-2-8CC445?logo=sfml&logoColor=white)
![Tiled](https://img.shields.io/badge/Tiled-TMX%20Map-6567CC)
![OpenAL](https://img.shields.io/badge/Audio-OpenAL-4B5563)

2D Mario-inspired platformer written in **C++** with **SFML 2** (`1280×720`). Control an animated fox character across platforms, jump with gravity physics, collect coins before the timer expires, and play with footstep and coin pickup sound effects.

## Features

- **2D Platformer Physics** — gravity (`1000 px/s²`), jumping, ground/platform AABB collision detection (`CheckCollisions`), and screen-boundary clamping.
- **Directional Sprite Animation** — multi-frame sprite sheet animations (`0.2 s` frame interval) for left, right, up, and down movement.
- **Coins & Timer HUD** — randomized valid coin placement, live coin counter, custom `sf::Timer` countdown, and end-of-round restart loop.
- **Audio Engine** — walking footsteps and coin collection sound effects via `SFML/Audio` + OpenAL.
- **Tiled Map Support** — includes `map.tmx`, `map.xml`, and `tinyxml` parser sources.

## Controls

| Key | Action |
|---|---|
| `A` / `D` | Move left / right |
| `W` | Jump (when grounded) |
| `Esc` | Exit game |

## Project Structure

```text
cpp-SFML/
└── Project_2/
    ├── Project_2.sln            # Visual Studio solution
    └── Project_2/
        ├── main.cpp             # Entry point
        ├── Game.h / Game.cpp    # Main game loop, input, physics, collisions & rendering
        ├── Timer.h / Timer.cpp  # In-game timer implementation
        ├── map.tmx / map.xml    # Tiled level map assets
        ├── tinyxml/             # XML parser for map files
        ├── FoxTwo/ & One/       # Character & sprite assets
        └── music/               # Sound effects & audio assets
```

## Build & Run

1. Open `Project_2/Project_2.sln` in **Visual Studio** (Windows, C++ desktop workload).
2. Ensure SFML 2 include/lib paths are linked in project properties (required SFML 2 runtime DLLs and `openal32.dll` are already placed alongside the project sources).
3. Select `Debug` or `Release` (`x64`) and press **F5** to build and launch.
