# ESP32 Solar Attic Fan Controller

A custom two-layer controller PCB that adds environmental sensing, solar monitoring, USB-C programming, and intelligent relay control to an existing solar-powered attic fan.

![KiCad 3D render of the controller PCB](docs/images/board-3d.png)

## What it demonstrates

- Mixed-source power design: a 65 V-capable solar buck and USB input feed a diode-ORed 5 V system rail.
- Embedded hardware integration: ESP32-WROOM-32E, CP2102N USB-UART, SHT40 sensing, ADC monitoring, and relay control.
- Power-aware design: hardware UVLO keeps the controller stable while firmware can make higher-level fan decisions.
- PCB production workflow: KiCad schematic/layout, RF keepout, BOM optimization, and JLCPCB assembly outputs.

## System architecture

```mermaid
flowchart LR
    S[Solar panel] --> B[LMR36510<br/>5 V buck]
    U[USB-C] --> O[Schottky power OR]
    B --> O
    O --> L[TLV76733<br/>3.3 V LDO]
    L --> E[ESP32-WROOM-32E]
    U --> C[CP2102N<br/>USB-UART]
    C --> E
    T[SHT40] <--> E
    S --> A[Solar ADC] --> E
    E --> R[External relay module]
    R --> F[Attic fan]
```

The fan-current path stays outside this PCB. The controller drives an external relay module, while the original solar wiring supplies the fan directly.

## Key hardware

- **Power:** LMR36510 wide-input buck, SS14 source isolation, TLV76733 3.3 V regulator
- **Control:** ESP32-WROOM-32E with manual BOOT and RESET controls
- **Programming:** USB-C and CP2102N USB-to-UART bridge
- **Sensing:** SHT40 temperature/humidity and filtered solar-voltage ADC input
- **Manufacturing:** primarily 0603 passives with production Gerbers, BOM, and placement data

## Repository map

| Path | Contents |
| --- | --- |
| [`hardware/kicad/`](hardware/kicad/) | KiCad schematic, PCB, and project files |
| [`manufacturing/`](manufacturing/) | JLCPCB Gerbers, BOM, and component placement file |
| [`docs/architecture.md`](docs/architecture.md) | Electrical architecture and design decisions |
| [`docs/bringup.md`](docs/bringup.md) | Staged first-power and validation procedure |

## Status

- Hardware design, routing, BOM selection, and JLCPCB order complete
- PCB DRC: 0 errors, 0 unconnected items, and 0 schematic/PCB parity issues
- Next: receive boards, verify rails, install the ESP32 and buttons, then begin firmware bring-up

## Notes

This is an in-progress portfolio snapshot. Verify the latest design and component revisions before manufacturing. No license is granted for commercial manufacture or redistribution.
