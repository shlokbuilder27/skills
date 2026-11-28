---
name: game-rpg-systems
description: Action RPG progression, ship/character stats, modular loadouts, loot drops, and persistent save state for browser 3D games. Use when designing leveling, upgrades, and inventory data models.
---
# game-rpg-systems

Data-driven RPG progression, modular ship/weapon loadouts, and persistent save-state architecture.

## When to Use

- Defining ship hulls, weapon modules, reactor cores, shield generators, and pilot perks.
- Implementing XP curves, scrap/salvage drops, and `localStorage` save/load with schema versioning.

## Steps

1. Store all items, stats, and enemies as typed JSON/TS registries (`data/weapons.ts`, `data/upgrades.ts`).
2. Compute effective stats (`dps`, `shieldCap`, `boostRegen`) via pure reducer functions from base hull + equipped modules.
3. Spawn physical glowing salvage orbs in 3D space on enemy kills that magnetically pull toward the player ship.
4. Wrap `localStorage` persistence in `try/catch` with a versioned schema and safe defaults.

## Gotchas

- Avoid multiplicative stat stacking that explodes DPS by 100x; use diminishing returns or flat + percentage tiers.
