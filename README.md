# Artemis Companion

**An open-source companion app for the CircuitMess NASA Artemis Watch — no age gate, no bloat, no unnecessary permissions.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform: Web Bluetooth](https://img.shields.io/badge/Platform-Web%20Bluetooth-00d4ff.svg)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Bluetooth_API)
[![Status: Alpha](https://img.shields.io/badge/Status-Alpha-orange.svg)]()

---

## Why This Exists

The official companion experience for the Artemis Watch points users toward Gadgetbridge — a fully capable app, but one that:

- **Requires a Google Play account** (13+ age gate), blocking younger kids from using their own watch
- **Requests an extensive permissions list** designed to support hundreds of devices, not just this one
- **Can fail to discover or connect** to the watch without clear error messaging
- Has a **discovery screen that looks identical to nRF Connect**, which is not a great first experience for a kids' STEM device

This project is a focused, from-scratch companion that does exactly what the Artemis Watch needs and nothing else. It runs as a **Progressive Web App** using the Web Bluetooth API — no app store, no account, no age gate. Open Chrome, connect, done.

---

## What's in This Repo

```
artemis-companion/
├── app/                    # The companion PWA (in development)
├── tools/
│   └── artemis-gatt-inspector.html   # BLE GATT discovery tool
├── docs/
│   ├── BLE_PROTOCOL.md     # Documented GATT services & characteristics
│   ├── HARDWARE.md         # Watch hardware reference (ESP32-S3, sensors)
│   └── CONTRIBUTING.md     # How to contribute
├── .github/
│   ├── ISSUE_TEMPLATE/     # Bug report & feature request templates
│   └── workflows/          # CI (future)
├── LICENSE                 # MIT
└── README.md               # This file
```

---

## Current Status

| Component | Status |
|---|---|
| GATT Inspector tool | ✅ Working |
| BLE protocol documentation | 🔄 In progress (needs GATT dump from device) |
| Companion PWA | 🔄 In development |
| Time sync | 📋 Planned |
| Notification forwarding | 📋 Planned |
| Sensor data dashboard | 📋 Planned |
| iOS support | ⚠️ Blocked (Web Bluetooth not supported in Safari) |

---

## Quick Start — GATT Inspector

Before the full companion app is ready, use the inspector to see everything your watch exposes over BLE.

**Requirements:** Chrome or Edge on Android or desktop. iOS Safari is not supported (Apple does not implement Web Bluetooth).

1. Download `tools/artemis-gatt-inspector.html`
2. Open it directly in Chrome (or serve it locally with `npx serve .`)
3. Power on your Artemis Watch
4. Click **SCAN & CONNECT** and select your watch from the browser dialog
5. The tool will enumerate all GATT services and characteristics
6. Click **READ ALL READABLE** to pull values from every accessible characteristic
7. Click **DOWNLOAD JSON** to save the full GATT dump

If you run the inspector against your watch and want to contribute, please open an issue and attach the JSON dump — this is the primary data source for documenting the BLE protocol.

---

## The Companion App (Coming)

The goal is a single HTML file that works with no install:

- **Time sync** — sets watch clock from phone automatically on connect
- **Notification forwarding** — calls, texts, app alerts pushed to the watch display
- **Sensor dashboard** — live accelerometer, gyroscope, and temperature data
- **Step counter** — daily activity tracking without a server or account
- **Watch face customization** — if the firmware exposes a write interface for it
- **No permissions beyond Bluetooth** — the browser dialog is the only ask

### Compatibility Target

| Platform | Browser | Status |
|---|---|---|
| Android | Chrome | ✅ Primary target |
| Windows | Chrome / Edge | ✅ Supported |
| macOS | Chrome | ✅ Supported |
| Linux | Chrome | ✅ Supported |
| iOS / iPadOS | Any | ❌ Apple blocks Web Bluetooth |
| Firefox | Any | ❌ No Web Bluetooth support |

For iOS users, a React Native or Swift wrapper around the same logic is on the long-term roadmap. Contributions welcome.

---

## Watch Hardware Reference

The Artemis Watch is built on:

- **MCU:** Espressif ESP32-S3-MINI-1-N4R2 (dual-core, WiFi + BLE 5.0)
- **Display:** 1.44" TFT (ST7735S driver), SPI interface
- **IMU:** STMicro LSM6DS3TR-C (6-axis accelerometer + gyroscope, I²C)
- **RTC:** NXP BM8563 (I²C, with 32.768kHz crystal backup)
- **Battery:** 600mAh Li-Po, USB-C charging via TP4054
- **Input:** Tilt lever (left/right/push), back/power button
- **Output:** Piezo buzzer, 6× LEDs (4 orange, 4 ice blue, 1 RGB)
- **Connectivity:** ESP32-S3 integrated BLE 5.0 + WiFi 802.11 b/g/n

Full schematic available from CircuitMess: [Artemis_Watch_2.0_schema.pdf](https://cdn.shopify.com/s/files/1/0552/3269/2430/files/Artemis_Watch_2.0_schema.pdf)

---

## Contributing

We especially need:

- **GATT dumps** from the watch (run the inspector, open an issue with the JSON)
- **BLE protocol reverse engineering** — what do the custom service UUIDs actually do?
- **iOS/React Native** experience for a future native wrapper
- **Documentation** — usage guides, watch face specs, API docs

See [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md) for guidelines.

---

## Legal

This project is independently developed and is **not affiliated with CircuitMess d.o.o. or NASA**. It communicates with the watch over standard Bluetooth Low Energy protocols using only publicly documented GATT standards and information obtained via BLE service discovery on hardware the contributors own.

The Artemis Watch firmware source code is available at [CircuitMess/GC_Artemis-Firmware](https://github.com/CircuitMess/GC_Artemis-Firmware). No firmware source code is incorporated into this project.

Licensed under the [MIT License](LICENSE).
