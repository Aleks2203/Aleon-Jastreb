# Јастреб (Jastreb)
### An Aleon fixed-wing pull-launch aircraft project

**Јастреб** (*Jastreb*, “Hawk”) is an Aleon experimental fixed-wing aircraft concept using a tractor/pull-propeller arrangement and a dedicated ground launch platform. It is **not VTOL**. The platform is an integral part of the system concept.

**Status:** Preliminary concept and component documentation  
**Project:** Aleon — Јастреб  
**Record initiated:** 14 December 2026

## Configuration

| Item | Preliminary record |
|---|---|
| Aircraft type | Fixed-wing, tractor-propeller |
| Propulsion | 2 × Velox V3 V2207, 2250 KV motors |
| ESCs | 2 × 40 A |
| Battery | 3S 5000 mAh LiPo |
| Controller | ESP32-WROOM |
| Receiver | FlySky FS-iA6B |
| Servo driver | PCA9685 |
| Servos | 2 × FS90; 2 × MG90S |
| Power conversion | LM2596 |
| Power splitter | XT60 Y-splitter |
| Lighting | 1 white LED |
| Material noted | PLA |
| Launch | Dedicated ground platform; not VTOL |

## Preliminary aerodynamic/design notes

Values transcribed from the original handwritten sheet; they are not independently validated performance data.

| Parameter | Recorded value |
|---|---:|
| Reynolds number, Re | 500,000 |
| Air density, ρ | 1.225 kg/m³ |
| Reference area, S | 0.03 m² |
| Velocity, V | 5.9 m/s |
| Lift coefficient, Cₗ | 1.2 |
| Lift, L | 0.8 N |
| Angle of attack, α | 8° |
| Ncrit | 5 |
| Chord, c | 0.1 m |
| Weight, W | 0.8 N |

Marked dimensions include 380, 320, 200, 150, 130, 127, 100, 80 and 30 mm, plus 8 cm and 20 cm. Datums are not yet established. The handwritten propeller designation is transcribed as **Gemfan 51477-3** and requires confirmation.

## Repository map

- `docs/design/` — design overview and original source sketches
- `docs/aerodynamics/` — preliminary aerodynamic notes
- `docs/electronics/` — electronics architecture
- `docs/launch-platform/` — launch platform concept
- `docs/verification/` — review and validation planning
- `docs/decisions/` — open design questions
- `hardware/bom/` — preliminary bill of materials
- `hardware/airframe/` — airframe records and future CAD
- `hardware/launch-platform/` — platform records and future CAD
- `firmware/` — future ESP32 firmware documentation
- `media/` — project media

## Engineering record

The two-motor/two-ESC configuration is intentional. All listed specifications remain preliminary until checked against exact component datasheets and project records. Sketch dimensions are not manufacturing drawings, and the repository does not imply flight readiness.

## Safety and scope

This is an experimental model-aircraft project. Any future testing requires appropriate supervision, a controlled permitted environment, and compliance with applicable aviation rules. No flight-readiness or safety certification is implied.

## Rights

Copyright © 2026 Aleon. All rights reserved. Project-specific original documentation, sketches, drawings, CAD, graphics, and software are reserved; no licence is granted to reproduce, redistribute, modify, or commercially exploit those materials without written permission. This notice does not claim ownership of general engineering principles, aerodynamic concepts, or commonplace aircraft configurations. See [COPYRIGHT.md](COPYRIGHT.md).

**Aleon — Јастреб**
