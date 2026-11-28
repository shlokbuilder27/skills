---
name: game-combat-weapons
description: Action RPG weapon systems, ballistics, pooling, and impact juice for Three.js. Use when building pulse cannons, homing missiles, railguns, cooldowns, and hit-feedback.
---
# game-combat-weapons

Tactile weapon systems, object-pooled projectiles, and combat juice for 3D space action.

## When to Use

- Implementing primary blasters, secondary missiles/railguns, energy/heat bars, and target lock-on.
- Adding hitstop, camera shake, hit-markers, and damage popups.

## Steps

1. Pre-allocate projectile pools (`Pool<Projectile>`) at scene boot; recycle instead of garbage-collecting.
2. Compute a predictive target-lead reticle (`targetPos + targetVel * timeToImpact`) for moving enemies.
3. Differentiate weapon roles: rapid kinetic/plasma for shields, heavy rail/missile for hull armor.
4. Trigger micro-camera trauma, hitstop (30ms), and crisp audio-visual hit markers on confirmed impact.

## Gotchas

- Never spawn projectiles from the camera center without converging toward the 3D raycast aim point, or shots will miss at close range.
