---
name: game-threejs-core
description: Modular Three.js + TypeScript + Vite game engine architecture. Use when scaffolding a multi-file 3D web game, setting up the fixed-timestep loop, state store, or asset/memory lifecycle.
---
# game-threejs-core

Clean, modular TypeScript + Three.js engine architecture designed for multi-file Antigravity 2.0 development and Vite bundling.

## When to Use

- Initializing the project directory structure (`engine/`, `systems/`, `entities/`, `shaders/`, `ui/`, `data/`).
- Implementing the main game loop, pause/resume states, and resize/DPR handling.

## Steps

1. Separate pure simulation state (`WorldState`) from Three.js scene objects so systems can be tested deterministically.
2. Clamp `dt` (`Math.min(rawDt, 0.05)`) and accumulate fixed `1/60s` physics steps.
3. Cap `renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))` and configure `ACESFilmicToneMapping`.
4. Centralize resource cleanup (`disposeScene()`) on mission restart or sector switch.

## Gotchas

- Avoid circular imports between `entities/` and `systems/`; communicate via a lightweight typed EventBus.
