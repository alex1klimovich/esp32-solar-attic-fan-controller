# An ESP32 controller for a solar attic fan

The fan already had a solar panel. I wanted to add temperature and humidity sensing and control the fan with a relay. I also wanted to be able to plug the board into my laptop and work on it indoors.

![KiCad render of my two-layer board](docs/images/board-3d.png)

The solar input goes through a buck converter. That output and USB-C feed the same 5 V rail through separate diodes. I added a hardware cutoff for low input voltage so the ESP32 doesn’t have to make that decision while its own power is dropping.

I sent the board to JLCPCB. Before I install the ESP32, I’ll check the 5 V and 3.3 V rails.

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

Verify the latest design and component revisions before manufacturing. No license is granted for commercial manufacture or redistribution.
