---
name: robotics-sim
description: Robotics kinematics, control, and physical-build stress tester tuned for Gemini 4 Argon. Use when the user is designing robot mechanics, PID control loops, sensor fusion, motor sizing, or competition strategies and wants edge-case math and failure checks.
allowed-tools: execute_bash google
---
# robotics-sim

Robotics kinematics, control, and physical-build stress tester tuned for Gemini 4 Argon. Models dynamics, PID tuning, sensor noise, and competition failure modes before physical testing.

## When to Use

- Sizing motors, batteries, gear ratios, or torque/payload margins for a robot.
- Tuning PID loops, line-following logic, odometry, or IMU/ultrasonic sensor fusion.
- Stress-testing a competition robot design for brownouts, slip, latency, or mechanical bottlenecks.

## Steps

1. **Extract Physical Constraints**: Gather mass, wheel radius, supply voltage, stall current, sensor update rates, and track/environment limits. Ask only for missing critical numbers.

2. **Model Equations and Margins**: Derive or simulate kinematics, power draw, and control response, explicitly flagging safety margins (such as brownout thresholds or thermal limits).

3. **Run Failure-Mode Checklist**: List the top 3 ways the physical build could fail in real-world testing and give a concrete bench test to catch each one early.

## Gotchas

- Never assume ideal friction, zero sensor noise, or infinite battery current.
- Separate theoretical simulation numbers from real-world empirical calibration steps.
