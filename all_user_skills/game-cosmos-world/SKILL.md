---
name: game-cosmos-world
description: Procedural 3D space environment builder in Three.js. Use when creating starfields, nebulae, atmospheric planets, asteroid fields, space stations, and large-scale sector layouts.
---
# game-cosmos-world

Procedural 3D cosmos builder for deep-space sectors, planets, nebulae, and orbital landmarks.

## When to Use

- Building the playable 3D space sector, skybox starfields, and planetary backdrops.
- Generating instanced asteroid belts and modular orbital stations.

## Steps

1. Render multi-layered parallax starfields using `THREE.Points` with varying point sizes and subtle color temperatures.
2. Build planets with a lit surface shader plus an outer `BackSide` Fresnel atmosphere rim-glow mesh.
3. Use `THREE.InstancedMesh` for asteroid fields (500-2000 rocks in 1 draw call) with per-instance rotation matrices.
4. Place bright landmark beacons (jump gates, stations, nebula cores) so players always have spatial orientation in 3D.

## Gotchas

- Keep playable combat within a +/- 2,000 unit radius around sector origin to avoid floating-point jitter.
