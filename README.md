# Paw-Care Aqua: ESP32-S3 Smart Pet Habitat Automation

An IoT-enabled automated aquatic habitat monitoring and control system powered by the **ESP32-S3 N16R8** and **ESP32-CAM (OV2640)**. Designed for reliable thermal regulation, scheduled feeding, oxygenation control, and remote live visual monitoring with offline NVS fail-safe protection.

---

## Key Features
* **Automated Environmental Control:** Closed-loop relay switching for water heater, aeration pump, and habitat lighting.
* **Scheduled Precision Feeding:** Servo-actuated (`SG90`) portion control with anti-jam sweep cycles.
* **Dual-Mode Live Camera Stream:** Local low-latency Wi-Fi MJPEG streaming paired with cloud-relayed JPEG snapshots (`OV2640`) and adaptive `AUTO DARK` flash control.
* **Offline NVS Fail-Safe:** Hardware watchdog and Non-Volatile Storage (NVS) state recovery ensure critical life-support relays default to safe states within 15 seconds of a network drop.
* **Electrical Protection:** Optocoupler-isolated 4-channel relay stage with inline `3A/5A` glass fuse protection.

---

## Hardware Architecture & Bill of Materials (BOM)

| Component | Specification / Model | Role |
| :--- | :--- | :--- |
| **Main Controller** | ESP32-S3 N16R8 | Core logic, Wi-Fi/MQTT telemetry, NVS fail-safe |
| **Vision Module** | ESP32-CAM (OV2640) | Live habitat video feed & low-light flash illumination |
| **Relay Driver** | 4-Channel 5V Optocoupler Relay | Isolated AC/DC switching for heater, pump, and light |
| **Feeder Actuator** | SG90 Micro Servo | Automated scheduled feeding mechanism |
| **Circuit Protection** | Inline Glass Fuse (`3A/5A`) | Overcurrent protection on main load rail |

---

## GPIO Pinout Reference

| ESP32-S3 Pin | Connected Module | Function |
| :--- | :--- | :--- |
| `GPIO 4` | Relay Channel 1 | Aquarium Heater Control |
| `GPIO 5` | Relay Channel 2 | Oxygen Air Pump Control |
| `GPIO 6` | Relay Channel 3 | Habitat LED Lighting |
| `GPIO 15` | SG90 Servo Signal | Automated Feeder Actuation |
| `5V / GND` | Power Bus | Regulated logic and relay coil supply |

---

## Repository Structure
```text
PawCare-Aqua-Smart-Habitat/
├── README.md                 # Project overview, BOM, and GPIO mapping
├── ARCHITECTURE.md           # Control loop, telemetry, and fail-safe flow
├── config.example.json       # Sanitized configuration template (no secrets)
├── .gitignore                # Excludes firmware source, keys, and local builds
└── docs/                     # Wiring diagrams, 3D enclosure renders, and build photos
```

---

## License & Intellectual Property Notice
This repository provides public documentation, hardware architecture, and system specifications for academic and portfolio demonstration. Proprietary firmware source code and cloud deployment credentials are maintained privately.

Youtube Link
https://youtu.be/1YgXyylHEkQ
