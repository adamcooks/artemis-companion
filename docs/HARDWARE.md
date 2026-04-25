# Artemis Watch Hardware Reference

This document summarizes the hardware inside the CircuitMess NASA Artemis Watch,
compiled from the publicly available schematic and community research.

**Schematic source:** [Artemis_Watch_2.0_schema.pdf](https://cdn.shopify.com/s/files/1/0552/3269/2430/files/Artemis_Watch_2.0_schema.pdf)

---

## Main MCU

**Espressif ESP32-S3-MINI-1-N4R2**
- Dual-core Xtensa LX7 @ up to 240MHz
- 4MB Flash, 2MB PSRAM
- 802.11 b/g/n WiFi
- Bluetooth 5.0 LE
- USB OTG (used for programming and charging)

GPIO assignments (from schematic):
| Signal | GPIO |
|---|---|
| I2C_SDA | IO8 |
| I2C_SCL | IO9 |
| TFT_SDA (MOSI) | IO35 |
| TFT_SCK | IO36 |
| TFT_DC | IO37 |
| TFT_RESET | IO38 |
| TFT_CS | IO26/SPICS1 |
| TFT_BL (backlight) | IO21 |
| USB_DETECT | IO13 |
| BATTERY_READ | IO14 |
| BUTTON (back/power) | IO0 |
| LEVER_LEFT | IO1 |
| LEVER_RIGHT | IO2 |
| LEVER_PUSH | IO3 |
| BUZZER | IO4 |
| RGB_R | IO5 |
| RGB_G | IO6 |
| RGB_B | IO7 |
| LED1 | IO10 |
| LED2 | IO11 |
| LED3 | IO12 |
| LED4 | IO15 |
| LED5 | IO16 |
| LED6 | IO17 |
| LDO_EN | IO18 |
| POWEROFF | IO46 |
| CALIB_EN | IO45 |
| GYRO_INT1 | IO39 |
| GYRO_INT2 | IO40 |

---

## Display

**1.44" TFT — ST7735S driver**
- Resolution: 128×128 (v1) / 128×160 (verify on v2)
- Interface: SPI
- Ribbon connector: FC10-S12DCT-00 (12-pin, pins down)
- Backlight: GPIO-controlled via transistor

---

## IMU (Inertial Measurement Unit)

**STMicroelectronics LSM6DS3TR-C**
- 6-axis: 3-axis accelerometer + 3-axis gyroscope
- Interface: I²C (address `0x6A` when SA0=0)
- Interrupt pins: INT1 → GPIO39, INT2 → GPIO40
- Features: step detection, tap detection, tilt detection, free-fall detection
- Full-scale: ±2/±4/±8/±16g (accel), ±125/±245/±500/±1000/±2000 dps (gyro)
- ODR: up to 6.66kHz (accel), 6.66kHz (gyro)

---

## Real-Time Clock

**NXP BM8563** (also sold as PCF8563 compatible)
- Interface: I²C (shared bus with IMU)
- Backup: 32.768kHz crystal (Y1/Y2 on schematic)
- Battery-backed timekeeping when main power is off
- Interrupt output → ESP32 INT pin

---

## Power System

**Charging IC:** TP4054 (single-cell Li-Po charger)
- Input: USB 5V (via J2 USB-C connector)
- Charge current set by PROG resistor

**LDO Regulator:** ME6217C33M5G
- Output: 3.3V for all digital logic
- Enable: GPIO-controlled (LDO_EN)

**Battery:** 600mAh Li-Po, JST-1.25 connector, 6cm leads

**Power switch:** Q6/Q7 (NCE2003 N-channel MOSFETs)
- POWEROFF signal from GPIO46 can cut power to the system

**Battery monitor:** ADC on GPIO14 via voltage divider

---

## Input

**Lever:** TM-2024A tilt switch module
- Three contacts: LEVER_LEFT (GPIO1), LEVER_RIGHT (GPIO2), LEVER_PUSH (GPIO3)
- Used for menu navigation (tilt left/right) and selection (push)

**Button:** TS-1101VS-C-A-A momentary switch
- Connected to GPIO0 (also the ESP32 bootloader pin — hold on power-on to enter flash mode)
- Used as back/power button in firmware

---

## Audio

**Piezo Buzzer:** FUET-8530H
- Driven via GPIO4 through a transistor (Q7A)
- PWM for tone generation

---

## LEDs

| LED | Color | GPIO |
|---|---|---|
| D5, D6 | Orange | GPIO10, GPIO11 |
| D7, D8 | Ice Blue | GPIO12, GPIO15 |
| D9, D10 | Ice Blue | GPIO16, GPIO17 |
| D4 | RGB (FM-B2020RGBA-HG) | GPIO5 (R), GPIO6 (G), GPIO7 (B) |

All LEDs driven through current-limiting resistor networks (RN5–RN12).

---

## USB

**USB-C Connector:** USB 2.0 only (D+/D- on GPIO19/GPIO20)
- VBUS detection → GPIO13
- Used for: firmware flashing, charging, serial console (UART0 on GPIO43/44)

---

## Programming

The watch can be programmed:
1. **Via USB** — connect to PC, hold BUTTON (GPIO0) while powering on to enter bootloader, then use `esptool` or the ESP-IDF flash command
2. **Via CircuitBlocks** — browser-based IDE at [code.circuitmess.com](https://code.circuitmess.com)
3. **Via Arduino IDE** — with ESP32-S3 board support installed
4. **Via MicroPython** — flash MicroPython firmware first, then upload `.py` files

To restore stock firmware: download from [GitHub releases](https://github.com/CircuitMess/GC_Artemis-Firmware/releases) and flash with esptool:
```bash
esptool -c esp32s3 -b 921600 -p <PORT> write_flash 0 Artemis-Firmware.bin
```
