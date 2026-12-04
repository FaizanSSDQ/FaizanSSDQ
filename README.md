<h1 align="center">Faizan Saleem Siddiqui</h1>

<p align="center">
  <b>Embedded Firmware Engineer</b> · BLE wearables · TWS audio · Zephyr / nRF52 / nRF54 · STM32 · ESP32 · DSP<br>
  Visiting Faculty, Embedded Systems · Quaid-i-Azam University, Islamabad
</p>

<p align="center">
  <a href="https://faizanssdq.github.io"><img src="https://img.shields.io/badge/Website-faizanssdq.github.io-2b6cb0?style=flat-square&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="https://www.linkedin.com/in/faizan-saleem-siddiqui-4411bb247/"><img src="https://img.shields.io/badge/LinkedIn-Faizan%20Saleem%20Siddiqui-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:faizansaleemsdq@yahoo.com"><img src="https://img.shields.io/badge/Email-faizansaleemsdq%40yahoo.com-6001D2?style=flat-square&logo=yahoo&logoColor=white" alt="Email"></a>
  <a href="https://x.com/Bilingual_USER"><img src="https://img.shields.io/badge/X-@Bilingual__USER-000000?style=flat-square&logo=x&logoColor=white" alt="X"></a>
  <a href="https://medium.com/@faizyrim.114978"><img src="https://img.shields.io/badge/Medium-articles-12100E?style=flat-square&logo=medium&logoColor=white" alt="Medium"></a>
</p>

<p align="center">
  <a href="https://faizanssdq.github.io"><img src="https://img.shields.io/badge/Visit%20My%20Website-faizanssdq.github.io-E2BD55?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=232326" alt="Visit My Website" height="56"></a>
</p>

---

### 👋 About me

I'm an electronics engineer who builds **firmware for battery-powered wireless devices**:
**BLE wearables** and **Bluetooth TWS audio**, with multi-channel data acquisition and real-time BLE streaming on nRF52 (Zephyr / nRF Connect SDK),
**secure OTA updates with MCUboot and signed images**, battery management, power
optimisation and multi-MCU charging-case firmware.

I also teach **Real-Time Systems** (STM32, FreeRTOS), **Microcontroller Interfacing** (ESP32)
and **AI/ML on Embedded Devices** (TinyML) as Visiting Faculty at Quaid-i-Azam University, where
I completed my BS in Electronics with the **1st position** in my batch.

🌍 **Open to embedded / firmware engineering roles worldwide.**

### 🔧 What I work on

- **Wireless & low-power firmware:** BLE peripherals, OTA-DFU with MCUboot, power profiling (PPK2), fuel gauges
- **Hardware security & edge AI:** nRF54 CRACEN/KMU keys, signed tamper-evident data, on-device learning models
- **Real-time systems:** Zephyr and FreeRTOS, DMA-driven acquisition, interrupt-safe design
- **Signal processing:** sampling, filtering, modulation and detection on microcontrollers
- **Bring-up & production:** hardware debugging, flashing and test of embedded devices

### 🩺 Health band & BLE wearables

Firmware designed for a health band on the **nRF52840** with **Zephyr RTOS**. The project structure is public in
[**Health-BLE-Wearable-Devices**](https://github.com/FaizanSSDQ/Health-BLE-Wearable-Devices); the source code is available on request.

| Project | What it shows |
|---|---|
| [**MotionCore**: wrist-motion intelligence for health bands](https://github.com/FaizanSSDQ/Health-BLE-Wearable-Devices/tree/main/motioncore-imu-healthband) | Bosch BMI270 IMU streamed at up to 1600 Hz through the sensor FIFO with exact sensor timestamps and live loss counters; desktop monitor with live 3D orientation, Mahony fusion, shock and free-fall detection and calibration |
| [**SkinSense**: optical wear detection for health bands](https://github.com/FaizanSSDQ/Health-BLE-Wearable-Devices/tree/main/skinsense-optical-wear-detection) | Infrared proximity sensing (ROHM RPR-0720) for on-wrist detection and skin contact; custom BLE GATT service for streaming and commands, hot-plug I²C recovery, distance calibration and a characterisation studio |

<img src="https://faizanssdq.github.io/assets/projects/motioncore.webp" alt="MotionCore monitor: live 3D orientation" width="49%"> <img src="https://faizanssdq.github.io/assets/projects/skinsense.webp" alt="SkinSense: optical wear detection" width="49%">

### 🔋 Power devices & battery management

Power-device design and its firmware in [**Embedded-Power-Systems**](https://github.com/FaizanSSDQ/Embedded-Power-Systems), and multi-battery monitors in [**Automation-and-Signal-Processing-Projects**](https://github.com/FaizanSSDQ/Automation-and-Signal-Processing-Projects) (showcases: documentation public, source code on request).

| Project | What it shows |
|---|---|
| [**FieldPower**: BLE field sensor power hub](https://github.com/FaizanSSDQ/Embedded-Power-Systems/tree/main/field-sensor-power-hub) | nRF52840 + TP4586 + INA3221 hub that powers two 5 V field sensors on their own schedules from a solar-charged Li-ion cell: rail sequencing, inrush blanking, three protection layers with exponential back-off, coulomb counting with OCV re-anchoring (0.6 % worst error over 96 h), SoC-based load shedding and BLE GATT control; 410 host checks and a field simulator |
| [**CellWatch**: secure 4-battery monitor with on-device AI](https://github.com/FaizanSSDQ/Automation-and-Signal-Processing-Projects/tree/main/nrf52/cellwatch-quad-battery-monitor) | nRF54LM20A + 4x MAX17262 behind a TCA9548A; BLE commands and Wi-Fi uploads to Firebase every 15 min with store-and-forward. A CRACEN/KMU hardware identity key signs a SHA-256 hash chain of all data (tamper-evident, verifiable); per-battery AI forecasts charge, estimates internal resistance and remaining life, and flags anomalies; DPPI cuts the Wi-Fi power in hardware; 383 host checks |
| [**Multi-battery monitor on ESP32-C3**](https://github.com/FaizanSSDQ/Automation-and-Signal-Processing-Projects/tree/main/esp32/multi-battery-monitor-esp32c3) | The same monitor on a single ESP32-C3 with ESP-IDF: NimBLE commands, direct HTTPS to Firebase with certificate checking, LAN web dashboard and on-device AI; built for a direct comparison with the nRF54 design |

<img src="https://raw.githubusercontent.com/FaizanSSDQ/Embedded-Power-Systems/main/field-sensor-power-hub/docs/fault_handling.png" alt="FieldPower fault handling: back-off and lockout" width="100%">

<img src="https://faizanssdq.github.io/assets/projects/cellwatch-pcb.png" alt="CellWatch PCB: nRF54LM20A, four MAX17262 battery slots and Wi-Fi module" width="49%"> <img src="https://faizanssdq.github.io/assets/projects/esp32c3-battery.png" alt="ESP32-C3 multi-battery monitor connection diagram" width="49%">

### 🚗 Autonomous driving (Python)

| Project | What it shows |
|---|---|
| [**Bicycle kinematic model for path prediction**](https://github.com/FaizanSSDQ/Automation-and-Signal-Processing-Projects/tree/main/python/bicycle-kinematic-model) | The kinematic bicycle model at the rear axle, centre of gravity and front axle with slip angle; circle, figure eight, spiral and lane change from steering inputs; validity measured against a dynamic tyre model; 3 s path prediction twice as accurate as CTRV, with a Monte-Carlo cone |
| [**Vehicle localisation with an ES-EKF**](https://github.com/FaizanSSDQ/Automation-and-Signal-Processing-Projects/tree/main/python/vehicle-localization-es-ekf) | 15-state error-state Kalman filter fusing 200 Hz IMU, GNSS and LiDAR with bias estimation: 12 cm RMSE, statistically consistent, survives a 30 s GNSS outage |
| [**Autonomous path tracking**](https://github.com/FaizanSSDQ/Automation-and-Signal-Processing-Projects/tree/main/python/autonomous-path-tracking) | Pure pursuit vs Stanley on a kinematic bicycle with actuator limits and a curvature-limited speed profile: Stanley holds 2 cm RMS on a 15 m/s lane change |

<img src="https://faizanssdq.github.io/assets/projects/py-bicycle.webp" alt="Path prediction with the kinematic bicycle model" width="49%"> <img src="https://faizanssdq.github.io/assets/projects/py-es-ekf.webp" alt="ES-EKF fused trajectory" width="49%">

### 📡 ESP32 & MATLAB signal processing

| Project | What it shows |
|---|---|
| [**ESP32 Wi-Fi logic analyzer**](https://github.com/FaizanSSDQ/Automation-and-Signal-Processing-Projects/tree/main/esp32/wifi-logic-analyzer) | 8 channels at up to 2 MS/s on a dedicated core, triggers with pre-trigger, UART and I²C decoding, browser viewer with VCD export |
| [**ESP32 Wi-Fi waveform generator**](https://github.com/FaizanSSDQ/Automation-and-Signal-Processing-Projects/tree/main/esp32/wifi-waveform-generator) | DDS into both DACs through DMA, PolyBLEP anti-aliasing, sweeps and browser control with a preview of the real samples |
| [**ESP32-CAM streaming server**](https://github.com/FaizanSSDQ/Automation-and-Signal-Processing-Projects/tree/main/esp32/esp32cam-streaming-server) | MJPEG video on its own server and core, login with lockout, stream token, snapshots and live camera settings |
| [**Bluetooth LE GFSK modem**](https://github.com/FaizanSSDQ/Automation-and-Signal-Processing-Projects/tree/main/matlab/ble-gfsk-modem) | LE 1M PHY in MATLAB: CRC-24, whitening, GFSK, access-address sync, carrier-offset removal; 0.1 % BER at 11.6 dB |
| [**PPG heart-rate estimator**](https://github.com/FaizanSSDQ/Automation-and-Signal-Processing-Projects/tree/main/matlab/ppg-heart-rate-estimator) | Wrist PPG with motion artefacts cleaned by NLMS using the accelerometer: 47.5 → 0.1 bpm error while running |
| [**IMU orientation fusion**](https://github.com/FaizanSSDQ/Automation-and-Signal-Processing-Projects/tree/main/matlab/imu-orientation-fusion) | Quaternions; complementary, Mahony and Madgwick filters against ground truth (1.05° tilt RMS); fall detection |

More ESP32 projects (robot car, ESP-NOW sensor network, radar) and MATLAB DSP projects (filter designer,
Fourier analysis) are in [**Automation-and-Signal-Processing-Projects**](https://github.com/FaizanSSDQ/Automation-and-Signal-Processing-Projects).

### ⭐ Featured projects

| Project | What it shows |
|---|---|
| [**FSK modem on STM32**](https://github.com/FaizanSSDQ/Automation-and-Signal-Processing-Projects/tree/main/stm32/fsk-modem) | 1000-baud FSK through DAC and ADC: NCO transmitter, sliding-correlator receiver, UART-style framing; bit error rate matches theory |
| [**Dual-channel ADC sampler**](https://github.com/FaizanSSDQ/Automation-and-Signal-Processing-Projects/tree/main/stm32/dual-channel-adc-dma-sampler) | Timer-triggered ADC scan, ping-pong circular DMA, integer statistics, CRC-framed UART DMA telemetry, Python live viewer |
| [**Automation, RTOS & signal processing**](https://github.com/FaizanSSDQ/Automation-and-Signal-Processing-Projects) | STM32, nRF52/nRF54, ESP32, MATLAB and Python projects, each documented as an engineering case study with CI |
| [**Streamlit web apps**](https://github.com/FaizanSSDQ/AI-Web-Apps-Python-using-Streamlit) | Seven Python apps (audio transcription, scraping, data visualisation, image editing) with 115 automated tests |
| [**Data engineering on AWS**](https://github.com/FaizanSSDQ/Data-Engineering-and-Visualization-Projects) | Batch and streaming pipelines, Airflow, Terraform, data quality and monitoring |

### 🧰 Tech stack

**Languages:** Embedded C, C++, Python, MATLAB
**RTOS & SDKs:** Zephyr, nRF Connect SDK, FreeRTOS, STM32 HAL / CubeIDE, ESP-IDF, Arduino
**MCUs:** Nordic nRF52 / nRF54, STM32 (F, L series), ESP32 / S3 / C3, WCH CH32V003, RP2040
**Protocols:** BLE, Bluetooth TWS audio, UART, SPI, QSPI, I2C, I2S, CAN, RS-485, Modbus RTU, LoRa
**Tools:** Nordic Power Profiler Kit II, oscilloscope and logic analyser, Git, GitHub Actions

### 💼 Experience

- **Embedded Systems & Firmware Engineer**, Private Firm, Working on End to End Product Firmware Development
- **Visiting Faculty, Embedded Systems**, Quaid-i-Azam University Islamabad,Taught the subjects of Embedded Systems, Real Time Systems, AI/ML
- **Embedded Systems Engineer**, CNGL Engineering · Sep 2025 – Oct 2025
- **Research Assistant, Autonomous Vehicles**, COMSIP Lab, Quaid-i-Azam University · Oct 2023 – Sep 2024

### 🎓 Education & awards

- **MS Electronics**, Quaid-i-Azam University Islamabad, CGPA 3.6: reinforcement learning for adaptive drone systems
- **BS Electronics**, Quaid-i-Azam University Islamabad, CGPA 3.8: **1st position**, QAU Merit Scholarship throughout
- PEEF Scholarship · Prime Minister's Youth Scholarship
- Certifications: IBM AI Engineering · Self-Driving Cars · Autonomous Vehicle Engineering · Machine Learning · Introduction to Data Engineering (DeepLearning.AI & AWS)
