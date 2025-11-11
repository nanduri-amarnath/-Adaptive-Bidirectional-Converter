# Adaptive Bidirectional Converter — Battery + Supercapacitor Hybrid

**Short:** Prototype of a bidirectional DC-DC converter that dynamically routes transient power to a supercapacitor and steady energy to the battery using an Adaptive Transient Management (ATM) controller. Includes real-time MCU control and IoT telemetry.

## Features
- Bidirectional buck-boost converter (24 V prototype)
- Adaptive Transient Management: predictive routing of transients to supercap
- Inner current PI control and outer mode manager (NORMAL / STM / RECHARGE)
- Telemetry via ESP32 (voltage, current, mode) for cloud logging
- Simulink model for functional validation + hardware prototype

## How to simulate (Simulink)
1. Build DC source → bidirectional converter → R load.
2. Implement ATM decision block (moving average + threshold).
3. Use PI inner loop for fast current control; simulate step load events.
4. Capture Battery current, Supercap current, Vcap, and compare peak/RMS.

## How to prototype (bench)
- Use low-voltage (12–36 V) power stage with MOSFET half-bridges, MOSFET drivers, inductor, supercap module and sensors.
- Implement control on STM32; ESP32 for telemetry.
- Ensure safety: fuses, low voltage during initial tests, use oscilloscope to observe gates.

## Resume line
Designed and prototyped an Adaptive Bidirectional Converter for battery–supercapacitor hybrid storage with predictive transient routing and IoT monitoring; validated in simulation and bench experiments.

## Extensions
- Add ML predictor for transient detection.
- Add regenerative braking / AC interface.
- Use advanced clock-gating style power management for gate drivers.

