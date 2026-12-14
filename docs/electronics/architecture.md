# Electronics architecture

## Component inventory
- 1 × ESP32-WROOM
- 2 × Velox V2207 V3, 2250 KV brushless motors
- 2 × 40 A ESCs
- 1 × 3S 5000 mAh LiPo battery
- 1 × LM2596 DC-DC converter
- 1 × XT60 Y-splitter
- 1 × FlySky FS-iA6B receiver
- 2 × FS90 servos
- 2 × MG90S servos
- 1 × PCA9685 servo driver
- 1 × white LED

The documented propulsion inventory is two motors and two ESCs. The Y-splitter is a distribution component; it does not mean the motors or ESCs are connected in series. ESP32-WROOM is the selected main controller, PCA9685 the selected servo-driver board, and LM2596 the listed DC-DC converter.

Before integration, document the complete power distribution, converter limits and thermal constraints, servo supply requirements, signal connections, common reference/grounding, connectors and protection, and receiver interface. This is a component record, not a wiring or assembly instruction.
