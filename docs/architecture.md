# Hardware Architecture

## Power path

The controller can operate from the fan's solar panel or from USB during development.

```text
Solar panel -> LMR36510 buck -> BUCK_5V --|>|--+
                                                 +-> 5V_SYS -> TLV76733 -> 3.3 V
USB-C -----------------------> USB_5V  --|>|--+
```

The LMR36510 accepts up to 65 V and regulates the solar input to 5 V. Two SS14 Schottky diodes prevent the solar and USB sources from backfeeding each other. A TLV76733 fixed LDO then supplies the ESP32 and 3.3 V peripherals.

The buck feedback divider uses 120 kΩ and 30 kΩ resistors, setting a nominal 5.0 V output while using readily available assembly parts.

## Brownout strategy

The LMR36510 enable divider provides a low hardware UVLO threshold: approximately 5.66 V rising and 5.16 V falling at the solar input. Its purpose is to keep the controller electronics out of an unstable undervoltage region—not to decide whether the fan has enough power to run.

During early measurements, the panel produced about 18.37 V open-circuit but collapsed to roughly 6.16 V with the fan connected. Firmware will therefore evaluate solar voltage after the relay closes and back off before retrying if the loaded voltage collapses.

## Control and sensing

The ESP32-WROOM-32E provides Wi-Fi, control logic, and ADC/I²C interfaces:

| Function | ESP32 signal |
| --- | --- |
| USB-UART TX/RX | GPIO3 / GPIO1 |
| BOOT | GPIO0 |
| SHT40 SDA/SCL | GPIO21 / GPIO22 |
| Relay control | GPIO23 |
| Solar-voltage ADC | GPIO34 |
| Reset | EN |

The SHT40 measures attic temperature and humidity over I²C. A 100 kΩ / 4.7 kΩ divider and 100 nF filter scale the solar-panel voltage for GPIO34; the nominal conversion is `Vsolar = Vadc × 22.28`, with final calibration performed against a multimeter.

## Fan interface

The PCB does not carry fan current. It supplies `5V_SYS`, ground, and a logic control signal to an external relay module. The relay contacts switch the original solar-to-fan power path and must be rated for the fan's DC startup and operating current.

## Layout priorities

- ESP32 antenna positioned at the board edge with copper, trace, via, and component keepout
- Short high-current loops around the buck input/output capacitors and switching components
- Small switch-node copper area to limit high-dV/dt coupling
- Ground pours on both layers with stitching vias
- Test points for solar, USB, buck, system 5 V, and 3.3 V rails

JLCPCB installs the SMD circuitry. The already-owned ESP32 module and BOOT/RESET buttons are intentionally fitted by hand after power-rail validation.
