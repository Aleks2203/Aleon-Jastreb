# Design overview

## Project identity
- Name: Јастреб (Jastreb / Hawk)
- Project owner/brand: Aleon
- Type: Fixed-wing pull-drone (tractor-propeller configuration)

## Concept
The aircraft is a fixed-wing design with propeller(s) at the front in a pulling arrangement. The concept includes a dedicated ground launch platform. The platform is part of the overall system, not an optional accessory.

## Preliminary configuration
- Two Velox V2207 V3, 2250 KV brushless motors
- Two 40 A ESCs
- 3S 5000 mAh LiPo battery
- Solar photovoltaic panels are part of the concept; array layout and electrical specification remain TBD
- ESP32-WROOM controller
- FlySky FS-iA6B receiver
- Two FS90 servos and two MG90S servos
- PCA9685 servo driver
- LM2596 DC-DC converter
- PLA noted as airframe material

## Solar integration
The solar-panel concept is recorded separately in [Solar power concept](solar-power.md). Panel count, dimensions, rated output, mass, mounting method, wiring, charge-control arrangement and measured contribution to endurance have not yet been confirmed. The solar array must not be treated as a substitute for the main battery or as a validated in-flight charging system.

## Status and limitations
This documents the concept and current component selection. It is not a validated aerodynamic design, structural substantiation, or flight-readiness assessment. Dimensions and performance values remain preliminary until checked against complete drawings and measurements.
