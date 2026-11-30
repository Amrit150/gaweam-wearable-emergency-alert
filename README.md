# GAWEAM — Gesture-Authenticated Wearable Emergency Alert Module

> **Patent Status:** Filed in India — Application No. `202611128413` (Nov 2026)  
> **Title:** *Gesture Authenticated Wearable Emergency Alert Module with Multi-Layer False Trigger Prevention (GAWEAM)*

GAWEAM is a discreet, jewellery-inspired wearable emergency alert system designed to trigger silent SOS alerts without requiring smartphone access, voice commands, or visible panic buttons—while eliminating accidental activations through a **three-layer false-trigger prevention pipeline**.

![GAWEAM Hardware Prototype](images/prototype.jpeg)

## How the 3-Layer False-Trigger Prevention Works

1. **Layer 1 — Touch Sequence Gate (`TTP223`):**  
   Monitors the capacitive touch sensor for a deliberate **Tap–Tap–Hold** sequence (two taps of `80–300 ms` followed by a `600–1500 ms` hold within a 3-second rolling window), discarding single accidental touches or clothing contact.
2. **Layer 2 — Motion Signature Validation (`LIS3DH` + DTW):**  
   Captures 100 Hz 3-axis acceleration during the gesture window and compares it against the user's enrolled template using **Dynamic Time Warping (DTW)** on the microcontroller (`~180 ms` execution on ATmega328P).
3. **Layer 3 — Temporal Interval Validator:**  
   Checks the inter-event timing ratios (`Tap1-to-Tap2` and `Tap2-to-Hold`) against the enrolled user's timing signature within a `±25%` tolerance window before dispatching the alert.

## Hardware Architecture & Pin Mapping

| Component | Specification | Arduino Uno Connection |
|---|---|---|
| Microcontroller | Arduino Uno (`ATmega328P`) | Core controller |
| Capacitive Touch Sensor | `TTP223` | `D2` (external interrupt, rising edge) |
| 3-Axis Accelerometer | `LIS3DH` (100 Hz ODR) | I2C (`SDA: A4`, `SCL: A5`) |
| GSM Module | `SIM800L` (Quad-band UART) | SoftwareSerial (`TX: D10`, `RX: D11`) |
| Power Stabilization | `1000 µF / 25V` decoupling cap | Across `SIM800L` `4.2V` `VCC` & `GND` (2A burst handling) |
| Status & Feedback | Red LED (`220 Ω`) + Active Buzzer | `D7` (LED), `D8` (Buzzer) |

## Experimental Results

- **True Positive Rate (TPR):** `95.3%` under normal conditions, `91.8%` under stress conditions (walking, outdoor, gloved hand) across 30 trial sessions (10 participants).
- **False Positive Rate (FPR):** `2.1%` across 300 non-gesture touch events (**83% reduction** in false triggers compared to single-sensor baseline).
- **Alert Dispatch Latency:** `< 2 s` mean SMS delivery in strong GSM signal (`1.9 s` 4G/strong, `3.4 s` 2G EDGE, `5.8 s` weak GSM); `< 50 ms` local LED/buzzer confirmation.
- **Power Profile:** `~55 mA` standby (`5V`), `~80 mA` active DTW processing, `1.8–2.0 A` peak GSM TX burst; `> 12 hours` standby on a `2200 mAh` USB power bank.

## Future Scope

- On-device TinyML adaptive gesture recognition
- Satellite fallback relay (e.g., Iridium RockBLOCK 9603) for zero-cellular regions
- Miniaturized PPG biometric liveness detection and custom SoC/wearable pendant PCB

## Inventors / Team

- **Amrit Kaur Rooprai**
- **Ch. Neha Singha**
- **Sumit Singh**
- **Dr. Rekha Chaudhary** (Faculty Mentor)
