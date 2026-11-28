---
name: game-character-rig
description: Procedural and GLTF 3D spaceship, mech, and character assembly in Three.js. Use when building articulated rigs, weapon hardpoints, thruster sockets, and procedural recoil or banking animations.
---
# game-character-rig

Hierarchical 3D rig assembly for spaceships, pilots, and enemy units in Three.js without external bloat.

## When to Use

- Constructing procedural 3D ships/mechs from composite geometries or loading compressed `.glb` rigs.
- Wiring pivot joints, rotating turrets, wing flaps, and weapon muzzle sockets.

## Steps

1. Group every entity into semantic child pivots (`hullPivot`, `leftWing`, `turretYaw`, `muzzleL`, `thrusterCore`).
2. Expose named `Object3D` socket nodes (`muzzleL`, `muzzleR`, `exhaust`) so VFX and weapons attach cleanly.
3. Drive procedural secondary motion (engine vibration, barrel recoil spring, banking tilt) from live velocity/fire state.
4. Normalize imported GLTF models to a consistent forward axis (`-Z`) and unit scale on load.

## Gotchas

- Never mutate vertex positions per frame for ship banking or recoil; animate child `Group` transforms instead.
