# Artemis Watch BLE Protocol

> **Status: In Progress**
> This document is being built from community GATT dumps. If you have a watch,
> run `tools/artemis-gatt-inspector.html` and open an issue with your JSON output.

---

## Overview

The Artemis Watch (CircuitMess, ESP32-S3) advertises over BLE 5.0. The watch
uses standard GATT services for device information and likely a custom service
or Nordic UART Service (NUS) profile for watch-specific communication.

The stock firmware uses Gadgetbridge-compatible pairing, which suggests it
implements some subset of the Gadgetbridge BLE protocol. This document tracks
what has been confirmed from hardware.

---

## Confirmed Device Information

| Field | Value |
|---|---|
| MCU | ESP32-S3-MINI-1-N4R2 |
| BLE Version | 5.0 |
| Advertised Name | `Artemis` *(to be confirmed)* |
| GATT Role | Peripheral (server) |

---

## Known GATT Services

### Standard Services (Expected)

These are standard Bluetooth SIG services that the watch likely exposes
based on its hardware:

| Service Name | UUID | Notes |
|---|---|---|
| Generic Access | `0x1800` | Device name, appearance |
| Generic Attribute | `0x1801` | Service changed indication |
| Device Information | `0x180A` | Manufacturer, model, firmware version |
| Battery Service | `0x180F` | Battery level percentage |
| Current Time | `0x1805` | Used for time sync from phone |

### Custom / Unconfirmed Services

> These will be populated from GATT dumps. Please contribute!

| Service UUID | Purpose | Confirmed By |
|---|---|---|
| TBD | Watch control / notifications | — |
| TBD | Sensor data streaming | — |
| TBD | Step counter / fitness | — |

---

## Known Characteristics

### Device Information (`0x180A`)

| Characteristic | UUID | Properties | Example Value |
|---|---|---|---|
| Manufacturer Name | `0x2A29` | Read | `CircuitMess` |
| Model Number | `0x2A24` | Read | `Artemis` |
| Firmware Revision | `0x2A26` | Read | TBD |
| Hardware Revision | `0x2A27` | Read | TBD |
| Software Revision | `0x2A28` | Read | TBD |

### Battery Service (`0x180F`)

| Characteristic | UUID | Properties | Format |
|---|---|---|---|
| Battery Level | `0x2A19` | Read, Notify | `uint8`, 0–100 (percent) |

### Current Time Service (`0x1805`)

| Characteristic | UUID | Properties | Format |
|---|---|---|---|
| Current Time | `0x2A2B` | Read, Write, Notify | See BT spec |
| Local Time Info | `0x2A0F` | Read | Timezone offset |

The Current Time characteristic format (per BT spec):
```
Bytes 0-1:  Year (uint16, little-endian)
Byte 2:     Month (1–12)
Byte 3:     Day (1–31)
Byte 4:     Hours (0–23)
Byte 5:     Minutes (0–59)
Byte 6:     Seconds (0–59)
Byte 7:     Day of week (1=Monday, 7=Sunday)
Byte 8:     Fractions256 (0–255, 1/256ths of a second)
Byte 9:     Adjust reason flags
```

---

## Notification Protocol

> **Unknown — needs GATT dump to determine custom service UUID**

The watch likely receives notifications via a write characteristic. Possible
implementations:
- **Gadgetbridge protocol** — if CircuitMess used the Gadgetbridge open protocol
- **Nordic UART Service (NUS)** — UUID `6E400001-B5A3-F393-E0A9-E50E24DCCA9E`
- **Custom CircuitMess protocol** — proprietary but discoverable via BLE inspection

Run the GATT inspector and check for any 128-bit UUIDs (custom services always
use 128-bit). These are the keys to the notification and sensor interfaces.

---

## Sensor Data

The LSM6DS3TR-C IMU (accelerometer + gyroscope) is connected to the ESP32-S3
via I²C. Whether raw sensor data is exposed over BLE is unknown — it depends
on the firmware implementation. Known register map for the IMU:

| Register | Address | Data |
|---|---|---|
| WHO_AM_I | `0x0F` | Should return `0x6A` |
| OUTX_L_G | `0x22` | Gyro X low byte |
| OUTX_H_G | `0x23` | Gyro X high byte |
| OUTY_L_G | `0x24` | Gyro Y low byte |
| OUTY_H_G | `0x25` | Gyro Y high byte |
| OUTZ_L_G | `0x26` | Gyro Z low byte |
| OUTZ_H_G | `0x27` | Gyro Z high byte |
| OUTX_L_A | `0x28` | Accel X low byte |
| OUTX_H_A | `0x29` | Accel X high byte |
| OUTY_L_A | `0x2A` | Accel Y low byte |
| OUTY_H_A | `0x2B` | Accel Y high byte |
| OUTZ_L_A | `0x2C` | Accel Z low byte |
| OUTZ_H_A | `0x2D` | Accel Z high byte |

---

## Connection Parameters

| Parameter | Value |
|---|---|
| Advertising interval | TBD |
| Connection interval | TBD |
| MTU | TBD |
| Pairing required | TBD |
| Bonding | TBD |

---

## References

- [ESP32-S3 BLE Documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/bluetooth/index.html)
- [LSM6DS3TR-C Datasheet](https://www.st.com/resource/en/datasheet/lsm6ds3tr-c.pdf)
- [BM8563 RTC Datasheet](https://www.nxp.com/docs/en/data-sheet/BM8563.pdf)
- [Gadgetbridge BLE Protocol](https://codeberg.org/Freeyourgadget/Gadgetbridge/wiki)
- [CircuitMess Artemis Firmware](https://github.com/CircuitMess/GC_Artemis-Firmware)
- [Artemis Watch Schematic](https://cdn.shopify.com/s/files/1/0552/3269/2430/files/Artemis_Watch_2.0_schema.pdf)
- [Bluetooth SIG GATT Specs](https://www.bluetooth.com/specifications/assigned-numbers/)
