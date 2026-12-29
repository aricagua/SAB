# ULAttendance (SAB) — Biometric Fingerprint Attendance System

**Developed at Universidad de Los Andes (ULA), Mérida, Venezuela**  
Authors: **Omar Andrade** & **Eduardo Sulbaran**

---

## Overview

**ULAttendance (SAB)** is an embedded biometric attendance and access-control system built on the **ESP32** microcontroller using **ESP-IDF** and **FreeRTOS**. Designed for educational and institutional environments, it combines fast fingerprint identification with local persistence, an interactive TFT/keypad UI, and network-synchronized timestamps.

---

## Key Features

- **Biometric Authentication:** Integrates the **AS608** optical fingerprint sensor for enrollment, matching, and verification.
- **Interactive On-Device UI:** Custom graphics and menu navigation using a **128x160 TFT display**, matrix **keypad**, and **buzzer/DTMF** audio feedback.
- **Persistent Data Storage:** Uses **NVS (Non-Volatile Storage)** for user profiles and **SD Card (SDMMC)** support for attendance logs.
- **Accurate Timekeeping:** Connects over **Wi-Fi** to synchronize real-time clocks via **SNTP**.
- **Modular ESP-IDF Architecture:** Organized into dedicated driver and service modules on top of FreeRTOS.

---

## Tech Stack & Hardware

- **Microcontroller:** ESP32
- **Peripherals:** AS608 Fingerprint Sensor, TFT Display (128x160), Matrix Keypad, SD Card, Buzzer
- **Firmware Framework:** ESP-IDF (C / FreeRTOS)
- **Storage & Networking:** NVS, SDMMC, Wi-Fi STA, SNTP

---

## Project Structure

```text
SAB/
├── main/
│   ├── main.c                     # Application entry point, Wi-Fi/SNTP setup & state machine
│   ├── driver_as608*.c / .h       # AS608 fingerprint sensor driver & ESP32 UART interface
│   ├── tft.c / draw.c / tft_font.h # TFT display driver and UI rendering routines
│   ├── keypad.c / dtmf.c          # Matrix keypad input and audio/DTMF feedback
│   ├── nvs_user_data_module.c     # NVS user record management
│   ├── sd_mmc.c                   # SD card storage interface
│   └── sntp_time_module.c         # SNTP clock synchronization
├── components/
│   └── sd_card/                   # Custom SD card component
└── CMakeLists.txt
```

---

## Getting Started

1. **Install ESP-IDF**  
   Follow the [official ESP-IDF Getting Started Guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/).

2. **Clone the repository**
   ```bash
   git clone https://github.com/aricagua/SAB.git
   cd SAB
   ```

3. **Configure Wi-Fi credentials**  
   Update `WIFI_SSID` and `WIFI_PASS` in `main/main.c` (and review hardware pin definitions if your wiring differs).

4. **Build, flash, and monitor**
   ```bash
   idf.py set-target esp32
   idf.py build
   idf.py -p <PORT> flash monitor
   ```

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
