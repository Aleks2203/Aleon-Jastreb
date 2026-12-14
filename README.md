# Јастреб (Jastreb)

**An Aleon fixed-wing pull-propeller UAV project**

Јастреб (Jastreb, “Hawk”) is a fixed-wing unmanned aircraft project developed under the Aleon name. This repository records the original concept, preliminary design notes, component selection, solar-power concept, airframe and launch-platform documentation, and future engineering work.

> **Project status:** Preliminary design and component documentation. Values transcribed from the original sketches are design notes, not independently validated performance data.

## Project structure
- [Design overview](docs/design/design-overview.md)
- [Solar power concept](docs/design/solar-power.md)
- [Original design sketches](docs/design/original-sketches/)
- [Preliminary aerodynamic notes](docs/aerodynamics/preliminary-notes.md)
- [Electronics architecture](docs/electronics/architecture.md)
- [Preliminary bill of materials](hardware/bom/preliminary-bom.csv)
- [Launch platform concept](docs/launch-platform/concept.md)
- [Verification and validation plan](docs/verification/validation-plan.md)
- [Open design questions](docs/decisions/open-questions.md)
- [Firmware notes](firmware/README.md)
- [Airframe notes](hardware/airframe/README.md)

## Configuration at a glance
| Item | Preliminary specification |
|---|---|
| Aircraft type | Fixed-wing, tractor/pull-propeller |
| Propulsion | Two brushless motors, two ESCs |
| Battery | 3S 5000 mAh LiPo |
| Solar power | Photovoltaic panels planned; count and electrical specification TBD |
| Solar array mass | Approximately 160 g discussed; unverified estimate |
| Radio receiver | FlySky FS-iA6B |
| Servo actuation | 2 × FS90 and 2 × MG90S |
| Servo driver | PCA9685 |
| Main controller | ESP32-WROOM |
| DC-DC converter | LM2596 |
| Structure material noted | PLA |
| Launch concept | Dedicated ground launch platform |

The two motors and two ESCs are intentional and are represented as such throughout this repository. Solar-panel specifications and their actual contribution to the aircraft's energy budget remain unverified.

## Documentation conventions
- Sketch values are transcribed as recorded and are not presented as proven results.
- Unconfirmed dimensions and component details are marked as preliminary.
- Changes to the design should be recorded in the project documentation and changelog.
- No flight-readiness or safety certification is implied by these documents.

## Rights and ownership
© 2026 Aleon. All rights reserved.

The project-specific documentation, original sketches, drawings, CAD files, photographs, and original software in this repository are reserved by their respective rights holder, except where a file states otherwise. No licence is granted to reproduce, redistribute, modify, or commercially exploit those materials without prior written permission.

General engineering principles, aerodynamic concepts, and commonplace aircraft configurations are not claimed as exclusive property by this notice.

See COPYRIGHT.md for the full notice.

---
**Aleon — Јастреб / Jastreb**
