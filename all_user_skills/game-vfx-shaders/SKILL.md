---
name: game-vfx-shaders
description: Heavy action VFX and custom GLSL shader patterns for Three.js. Use when building engine thrusters, plasma bolts, laser beams, shield impact ripples, explosions, and bloom post-processing.
---
# game-vfx-shaders

High-impact action VFX and GLSL shader toolkit for Three.js space combat.

## When to Use

- Creating custom weapon beams, thruster plumes, energy shields, warp-jump streaks, and shockwave rings.
- Setting up `EffectComposer` with `RenderPass` and `UnrealBloomPass`.

## Steps

1. Use additive blending (`THREE.AdditiveBlending`, `depthWrite: false`) for energy beams, thrusters, and sparks.
2. Drive shield impact ripples with a uniform `uHitPoint` and `uHitTime` decaying over 0.45s.
3. Pre-allocate a fixed ring buffer of explosion/spark particles (no `new THREE.Mesh` during combat).
4. Pair every major explosion with a 1-frame point-light flash, expanding shockwave torus, and debris burst.

## Gotchas

- Transparent additive meshes must set `depthWrite: false` or they will punch dark squares into stars behind them.
