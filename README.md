# Tool Development — CyberRunner

Documentation, hardware specifications, and firmware artifacts for **CyberRunner**, a custom ESP32-S3 touchscreen cybersecurity toolkit designed for authorized wireless and hardware security testing.

## Repository Contents

- `CyberRunner.bin` — Firmware binary
- `Devil_Twin_V2` — Related project artifact
- `README.md` — Project overview and hardware notes

## Hardware

| Component | Details |
| --- | --- |
| Microcontroller | ESP32-S3 (Wi-Fi, BLE, USB HID) |
| Display | 2.4–3.5 inch SPI TFT/IPS touchscreen (LVGL) |
| Power | LiPo battery with TP4056 charger or 18650 pack, USB-C |
| Storage | SD card module for payloads, logs, and configs |
| Expansion | Optional GPIO / I2C / UART add-ons (GPS, RFID/NFC, LoRa, IR) |

## Software Stack

- **Framework:** Arduino IDE / PlatformIO (C++)
- **UI:** LVGL touchscreen menus (`TFT_eSPI`)
- **Networking & Radio:** `esp_wifi`, `WiFi`, `esp_bt`, `BLEDevice`, `ESPAsyncWebServer`
- **USB & Storage:** `HID-Project`, `SD`, `SPI`, `FS`

## Modules & Concepts

- **Wi-Fi testing:** Deauthentication frame tests (`esp_wifi_80211_tx`), beacon flooding, and captive-portal evil twin lab demos
- **BLE scanning:** Nearby BLE device discovery (within ESP32 hardware limits)
- **USB HID:** Pre-scripted keyboard payload injection from SD card
- **Local Web UI:** Optional hotspot dashboard for remote control from a phone or laptop

## SD Card Layout

- `payloads/hid/` — Keystroke scripts
- `logs/` — Scan and test logs
- `configs/` — Device settings

## Planned Improvements

- Encrypted credential storage
- LoRa communication module support
- Companion mobile and PC log-sync clients

## Authorization Notice

CyberRunner is intended strictly for educational use, research, and authorized security testing on equipment and networks you own or have written permission to assess.
