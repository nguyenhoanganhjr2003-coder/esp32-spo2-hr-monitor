# ESP32 SpO₂ & Heart Rate Monitoring System (Hardware · PCB · DSP Firmware · Web · 3D Enclosure)

Complete end-to-end biomedical IoT device measuring **Heart Rate (BPM)** and **Blood Oxygen Saturation (SpO₂)** using **ESP32 + MAX30102 + OLED SSD1306**, engineered from concept and schematic through 2-layer PCB fabrication, DSP embedded firmware, onboard Web Dashboard, and custom 3D-printed enclosure.

<p align="center">
  <img src="media/product_1.jpg" width="46%" alt="Finished Device 1" />
  <img src="media/product_2.jpg" width="46%" alt="Finished Device 2" />
</p>

---

## Engineering Highlights

| Layer | Implementation Details | Folder |
| :--- | :--- | :--- |
| **1. Concept, Report & Test Data** | Full biomedical engineering report, presentation script, real PDF test sheets & CSV history export | [`docs/`](docs/) |
| **2. Schematic & 2-Layer PCB** | Custom schematic & DRC-verified 2-layer PCB (`KiCad` + manufacturing `Gerbers`) for ESP32, MAX30102, OLED SSD1306 & power stage | [`pcb/`](pcb/) |
| **3. Embedded Firmware & DSP** | 3,500+ line **C/C++ ESP32 firmware**: direct 32-sample MAX30102 hardware FIFO at **100 Hz** (400 kHz I2C), 2nd-order **Butterworth bandpass filter (0.5–4 Hz)**, adaptive peak detection, Maxim SpO₂ calibration, **LED AGC (1.6–51 mA)**, Perfusion Index (PI) & quality score (0–100) | [`firmware_web/`](firmware_web/) |
| **4. Embedded Web Dashboard & API** | On-device Wi-Fi AP (`192.168.4.1`) serving real-time **PPG waveform dashboard** (250 ms polling via `GET /api/live`), 100-session flash storage (`GET/POST /api/history`), CSV & printable PDF report export | [`firmware_web/`](firmware_web/) |
| **5. 3D-Printed Enclosure** | 4-part custom 3D-printable enclosure (`.stl` & `.3mf`): base, top lid, MAX30102 optical light-shielding hood, and embossed nameplate | [`enclosure_3d/`](enclosure_3d/) |

---

## Visual Showcase

### Schematic & 2-Layer PCB Layout
<p align="center">
  <img src="pcb/schematic.png" width="48%" alt="Schematic" />
  <img src="pcb/pcb_layout.png" width="48%" alt="PCB Layout" />
</p>

### Real-Time PPG Web Dashboard
<p align="center">
  <img src="media/web_dashboard.png" width="85%" alt="Web Dashboard" />
</p>

### 3D Enclosure Design (STL / 3MF)
<p align="center">
  <img src="enclosure_3d/preview_3d_detail.png" width="48%" alt="3D Enclosure Detail" />
  <img src="enclosure_3d/preview_layout_section.png" width="48%" alt="3D Layout and Cross Section" />
</p>

---

## Tech Stack
- **MCU & Sensors:** ESP32 DevKit V1 · MAX30102 Optical Sensor (I2C 400 kHz) · SSD1306 OLED 128×64
- **Firmware & DSP:** Embedded C/C++, Hardware FIFO, 2nd-Order Butterworth Bandpass Filter, Adaptive Peak Detection, AGC
- **Web & REST API:** Embedded HTTP WebServer, JSON REST API (`/api/live`, `/api/history`), HTML5 Real-Time PPG Chart, CSV/PDF Export
- **Hardware & 3D CAD:** KiCad 10 / Altium Designer (2-Layer PCB, Gerbers) · 3D Printable Enclosure (STL / 3MF)
