---
name: robotics-sim
description: Robotics kinematics, control, and physical-build stress tester tuned for Gemini 4 Argon.
---
# robotics-sim

Models dynamics, PID tuning, sensor noise, and competition failure modes before physical testing.

## Steps
1. **Extract Physical Constraints**: Gather mass, wheel radius, supply voltage, stall current, sensor update rates, and track/environment limits.
2. **Model Equations and Margins**: Derive or simulate kinematics, power draw, and control response, explicitly flagging brownout/thermal margins.
3. **Run Failure-Mode Checklist**: List the top 3 ways the physical build could fail in real-world testing and give a concrete bench test to catch each one early.
