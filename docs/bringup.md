# Board Bring-Up

Bring up the assembled board before installing the ESP32 module.

## 1. Unpowered inspection

- Confirm IC orientation, diode polarity, USB-C joints, and exposed-pad soldering.
- Inspect for bridges or displaced passives.
- Measure resistance from `3.3V`, `5V_SYS`, `BUCK_5V`, and `Solar+` to ground; investigate any apparent short before applying power.

## 2. USB-only test

Connect a current-limited USB source with the solar input disconnected.

Expected measurements:

| Rail | Expected value |
| --- | --- |
| `USB_5V` | approximately 5 V |
| `5V_SYS` | approximately 4.6–4.9 V |
| `3.3V` | approximately 3.30 V |

Confirm that the CP2102N enumerates as a USB serial device.

## 3. Solar-buck test

Use a current-limited bench supply on the solar input when possible. Increase the input slowly:

- Below UVLO, `BUCK_5V` should remain off.
- Above approximately 5.7 V, `BUCK_5V` should regulate near 5.0 V.
- Verify `5V_SYS` and 3.3 V again under solar power.

Check source isolation in both directions: USB must not drive the solar input, and solar power must not drive USB VBUS.

## 4. Install hand-fitted parts

After the rails pass inspection:

1. Install the ESP32-WROOM-32E with flux and controlled hot air.
2. Inspect every castellated joint under magnification.
3. Install the BOOT and RESET buttons.
4. Recheck 3.3 V-to-ground resistance before powering the completed board.

## 5. First flash

To enter the UART bootloader manually:

1. Hold **BOOT**.
2. Press and release **RESET**.
3. Release **BOOT**.
4. Start the firmware upload over USB-C.

Initial firmware tests should verify the SHT40 at address `0x44`, solar ADC calibration, relay polarity, and retry behavior when panel voltage collapses under fan load.

## Installation safety

Fuse the solar control branch appropriately, verify the external relay's DC contact rating, and use wiring sized for the fan's startup and operating current. Attic temperature, enclosure ventilation, and sensor placement must be considered before permanent installation.
