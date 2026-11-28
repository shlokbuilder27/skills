---
name: game-enemy-ai
description: Finite-state machine and squad AI for 3D space and action RPG enemies. Use when building patrol, flank, telegraph wind-ups, boss phases, and fair dodgeable combat patterns.
---
# game-enemy-ai

Readable, fair, and exciting enemy AI for 3D space dogfights and boss encounters.

## When to Use

- Implementing enemy fighter drones, gunships, and multi-phase cosmos bosses.
- Designing attack telegraphing, flanking orbits, and squad spacing.

## Steps

1. Use a clean FSM (`PATROL` -> `APPROACH` -> `TELEGRAPH` -> `ATTACK` -> `EVADE`) per enemy unit.
2. Add separation steering so enemy ships never clump into a single overlapping mesh.
3. Enforce a visible 0.5-0.9s telegraph glow/beam-charge before high-damage attacks so skilled players can dodge.
4. Structure bosses into 2-3 HP-gated phases that introduce a new spatial pattern rather than just inflating HP.

## Gotchas

- Aim-bot enemies that fire with zero spread or zero telegraph feel unfair; lead-aim with a tunable reaction lag.
