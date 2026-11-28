---
name: game-flight-physics
description: Arcade-tactical 6-DoF spaceship and character flight controller for Three.js. Use when implementing pitch/yaw/roll, boost, drift, camera chase-rig, and 3D spatial collision.
---
# game-flight-physics

Responsive 6-DoF spaceship flight physics and third-person chase camera rig.

## When to Use

- Writing player flight controls (WASD + Mouse aim, boost, barrel roll/dodge, brake).
- Implementing smooth spring-damped chase camera and FOV warp on boost.

## Steps

1. Apply thrust along the ship's local forward vector and damp velocity each tick for crisp arcade-tactical handling.
2. Smoothly bank the ship mesh into turns (`roll`) while keeping quaternion orientation gimbal-lock free.
3. Interpolate chase camera position and FOV (`60 -> 78 deg` on boost) using exponential damping (`1 - Math.exp(-k * dt)`).
4. Use swept sphere-vs-sphere and capsule checks for high-speed projectiles so fast bolts never tunnel through targets.

## Gotchas

- Euler angles (`rotation.x/y/z`) cause gimbal lock in 6-DoF space flight; always integrate ship orientation with `THREE.Quaternion`.
