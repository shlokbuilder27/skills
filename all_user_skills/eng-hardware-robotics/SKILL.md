---
name: eng-hardware-robotics
description: Master embedded electronics, PCB power integrity, robotics kinematics, PID/control systems, and physical bench-testing skill triggered by @eng-hardware-robotics. Enforces PDN decoupling, brownout/thermal margins, sensor noise modeling, and real-world failure-mode checklists.
allowed-tools: execute_bash google
---
# eng-hardware-robotics

Master hardware, embedded systems, and robotics engineering skill triggered by `@eng-hardware-robotics`. Grounds microcontroller builds, power delivery, motor sizing, and control loops in real electrical and mechanical physics.

## When to Use

- Designing or auditing ESP/Arduino/STM32 circuits, power rails, relays, motor drivers, sensors, or PCBs.
- Sizing motors, torque, gear ratios, batteries, and buck converters for robots or physical prototypes.
- Tuning PID/state-machine control loops and diagnosing brownouts, EMI, ground bounce, or I2C/UART glitches.

## Steps

1. **Audit Power Delivery Network (PDN) and Safety First**:

   - Verify every voltage rail, peak/stall current draw, logic-level compatibility (3.3V vs 5V), flyback diodes for inductive loads, and decoupling/bulk capacitors to prevent brownout resets and ground bounce.
   - Flag any mixed-signal noise path between motor power and MCU logic immediately.

2. **Model Mechanics and Control Margins**: Calculate torque, payload, power dissipation, and control update latency; separate ideal simulation values from real-world friction, backlash, and sensor noise.

3. **Deliver a Bench Bring-Up Sequence**:

   - Step 1: Unpowered continuity and polarity check with multimeter.
   - Step 2: Logic-only test without motor load.
   - Step 3: Load test with limit switches, thermal check, and failure-mode verification.

## Gotchas

- Never recommend wiring motors or relays directly to an MCU rail without verifying current limits, isolation, and buck-converter capacity.
- Never assume ideal batteries, zero wire resistance, or clean sensor signals on a real physical bench.
