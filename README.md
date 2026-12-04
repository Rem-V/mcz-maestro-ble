# Intro

This project is a fork based on the excellent work done by [foyewmaddeeb/mcz-maestro-ble](https://github.com/foyewmaddeeb/mcz-maestro-ble)

I had to modify it because the original program connects to the stove via Bluetooth and never releases the connection.

As it happens, I own an MCZ Easy remote control (Bluetooth), which allows me to adjust the temperature and, more importantly, read the actual room temperature (which is much more accurate than the temperature measured by the stove itself).

This version therefore introduces an operating mode based on regular connection/disconnection cycles, allowing the remote control and the gateway to take turns communicating with the stove.

Commands are slightly less responsive (you have to wait for the next cycle), but this works perfectly fine for me.

**New settings to look at:**

```
BLE_CYCLE_MODE 1 	// 1 = short sessions, 0 = permanent connection (old behaviour)
BLE_PAUSE_MS 30000 	// pause between two connection windows
```
# MCZ Oven Local Bridge

The goal of this project is to provide local access to *your* oven without relying on the MCZ cloud. It acts as a bridge that connects to your oven's display via Bluetooth and forwards the data over Wi-Fi to an MQTT server.

Home Assistant integration is included — all entities are discovered automatically, so no separate integration is required.

## Build Targets

There are two build targets:

**Generic ESP32** (Bluetooth ↔ Wi-Fi bridge):

```bash
platformio run -e esp32dev
```

**CYD display:**

```bash
platformio run -e cyd
```

> **Note:** You need to copy `config_example.h` to `config.h` first.

More information about the CYD can be found at:
https://github.com/witnessmenow/ESP32-Cheap-Yellow-Display

## Upload

```bash
platformio run -e <target> --target upload --upload-port "$PORT"
```

## Disabling the Cloud Connection

With this solution in place, you can disable the oven's Wi-Fi connection entirely. If you prefer to block the connection at your router instead, note that the oven tries to reach the hostname *m.maestro.mcz.it*.

## Pairing

For the Bluetooth connection to work, the oven display must be in pairing mode. Press **+** and **−** simultaneously to toggle Bluetooth off and on. Alternatively, disconnect the oven from power for a few seconds — after a reboot, the display is also in pairing mode.

## Remote Control

Perhaps someone can provide the firmware and some photos of the inside of the MCZ remote control (4022002). We would like to understand how the external room thermostat works.

The pinout of the ESP32 inside the Maestro M2 oven display is as follows:

* unused (J1)
* 3.3 V VCC
* TX
* RX
* EN
* IO0
* unused
* GND

To flash it, IO0 must be pulled to GND during reset.

## Possible Future Projects

With this codebase, it would be possible to replace the oven display entirely — the display and the oven mainboard speak the same protocol.
