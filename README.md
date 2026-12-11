<div align="center">

# 😴 Wearable Device for Sleep Apnea Monitoring

### *A low-cost, ESP32-powered wearable that watches your breathing while you sleep*

![ESP32](https://img.shields.io/badge/MCU-ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/IDE-Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![IoT](https://img.shields.io/badge/Tech-IoT-2E86DE?style=for-the-badge)
![Healthcare](https://img.shields.io/badge/Domain-Healthcare-27AE60?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Prototype-F39C12?style=for-the-badge)

**B.Tech. Project · Electronics & Telecommunication Engineering**
Government College of Engineering Nagpur · 2025-2026

[Overview](#-overview) •
[Features](#-features) •
[Hardware](#-hardware-components) •
[How It Works](#-how-it-works) •
[Results](#-results) •
[Team](#-team)

</div>

---

> [!WARNING]
> This is an **academic prototype** for preliminary monitoring and early detection. It is **not a certified medical device** and does not replace polysomnography or professional medical diagnosis.

---

## 🌙 Overview

**Sleep apnea** is a common but underdiagnosed disorder where breathing repeatedly stops and starts during sleep. It causes oxygen drops, broken sleep, and long-term risks such as hypertension and heart disease.

The gold-standard test, **polysomnography (PSG)**, is expensive, needs an overnight stay in a sleep lab, and is unsuitable for long-term monitoring.

**This project offers an affordable, home-friendly alternative.** An **ESP32** reads a pulse oximeter (**MAX30102**) and an accelerometer/gyroscope (**MPU6050**), runs a threshold-based algorithm, and raises a buzzer/LED alert when it detects a possible apnea event. Data can also be streamed over **Wi-Fi** for remote monitoring.

| 🏥 Conventional (PSG) | 💡 This Project |
|:---:|:---:|
| Expensive | Low cost |
| Overnight lab stay | Home use |
| Not portable | Wearable & portable |
| Single-night snapshot | Continuous monitoring |
| No instant remote alerts | Real-time local + remote alerts |

---

## ✨ Features

- 🫁 **Real-time monitoring** of SpO₂, heart rate, chest movement and posture
- 🧠 **Threshold-based apnea detection** that fuses motion and oxygen data to cut false alarms
- 🔔 **Instant local alerts** via buzzer / LED / vibration motor
- ☁️ **Wi-Fi connectivity** for cloud upload and remote monitoring
- 📊 **Live dashboard** with `NORMAL` / `ALERT` status and real-time graphs
- 🔋 **Battery-powered, compact PCB** design
- 💸 **Affordable** and simple to use at home

---

## 🔧 Hardware Components

| # | Component | Model | Role |
|:-:|-----------|-------|------|
| 1 | 🩸 SpO₂ & heart-rate sensor | **MAX30102** | Photoplethysmography with red + IR LEDs |
| 2 | 🧭 Accelerometer + gyroscope | **MPU6050** | Chest movement, body motion, posture |
| 3 | 🧩 Microcontroller | **ESP32** | Processing, detection logic, Wi-Fi/Bluetooth |
| 4 | 🔊 Alert output | Buzzer / LED / vibration motor | Local audible & visual alerts |
| 5 | 🔋 Power | 3.7 V Li-ion (18650) / USB, 3.3 V-5 V | Powers the system |
| 6 | 🟩 PCB | Custom | Compact, low-noise permanent assembly |
| 7 | 🖥️ Display *(optional)* | 0.96" I2C OLED | Local status display |

> 🔌 **Interfacing:** MAX30102 and MPU6050 share the ESP32's **I2C bus** (common SDA/SCL), run from the ESP32's **3.3 V** supply, and share a common ground.

<!-- Add your photos here:
<p align="center"><img src="images/hardware-setup.jpg" width="600" alt="Hardware setup"></p>
-->

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    A["🧭 MPU6050<br/>Chest Movement"] --> E
    B["🩸 MAX30102<br/>SpO₂ & Heart Rate"] --> E
    E["🧩 ESP32<br/>Apnea Detection Algorithm"] --> F["🔊 Buzzer / LED<br/>Local Alert"]
    E --> G["🖥️ OLED<br/>Status Display"]
    E -- Wi-Fi --> H["☁️ Cloud Server"]
    H --> I["📱 Web / Mobile App<br/>Remote Alerts & Logs"]
```

---

## ⚙️ How It Works

1. **Sense** 🧭: The MPU6050 captures the tiny rhythmic motion of the chest during breathing, while the MAX30102 measures SpO₂ and heart rate using red and infrared light.
2. **Process** 🧩: The ESP32 reads both sensors over I2C and checks whether breathing and oxygen levels are within safe limits.
3. **Detect** 🚨: If chest movement stops or drops sharply **and** SpO₂ falls below the threshold, the event is flagged as potential apnea.
4. **Alert** 🔔: The buzzer/LED fires immediately and data is pushed to the cloud for caregivers.

### 🎯 Detection Thresholds

| Parameter | Threshold | Indicates |
|-----------|:---------:|-----------|
| 🩸 SpO₂ | **< 90 %** | Oxygen desaturation |
| 🫁 Breathing / chest movement | **None for ~20 s** | Breathing pause |

> Combining **both** conditions makes detection more reliable than relying on SpO₂ alone.

### 🔄 Algorithm Flow

```mermaid
flowchart TD
    S([▶ Start]) --> I[Initialize ESP32 and sensors]
    I --> R[Read SpO₂, heart rate, chest movement]
    R --> C{SpO₂ below threshold<br/>or no breathing > 20 s?}
    C -- No --> N[Normal sleep monitoring]
    N --> R
    C -- Yes --> A[🚨 Apnea event detected]
    A --> T[Trigger buzzer / LED / vibration]
    T --> U[Send data to cloud]
    U --> R
```

---

## 🚀 Getting Started

### 📋 Prerequisites

- Arduino IDE with **ESP32 board support**
- Libraries for **MAX30102** (e.g. SparkFun MAX3010x) and **MPU6050** (e.g. Adafruit MPU6050)
- ESP32 board, sensors, buzzer/LED, battery or USB power

### 🛠️ Setup

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

1. 🔌 Wire the components following the circuit diagram (sensors on the shared I2C bus, buzzer/LED on an ESP32 GPIO, common ground).
2. 📂 Open the firmware sketch in the **Arduino IDE**.
3. 🎛️ Select your **ESP32 board** and **COM port**.
4. 📶 Enter your **Wi-Fi credentials** (and cloud settings) in the code.
5. ⬆️ **Upload** and open the **Serial Monitor** to see live readings.
6. 🧍 Clip the pulse oximeter to a finger, place the accelerometer on the chest, and power on.

---

## 📈 Results

The prototype was tested under **controlled, simulated conditions** by restricting chest movement and lowering oxygen levels.

| Condition | Observation |
|-----------|-------------|
| ✅ Normal breathing | Stable chest motion, SpO₂ ≈ **95-99 %**, status `NORMAL`, no alert |
| 🚨 Simulated apnea | No breathing/movement for ~**20 s** with SpO₂ below ~**90 %** → status `ALERT`, buzzer/LED on, data sent to cloud |

### 🧪 Test Cases

| Test | SpO₂ (%) | Movement | Result |
|:----:|:--------:|:--------:|:------:|
| 1 | 97 | Normal | ✅ Normal |
| 2 | 95 | Low | ✅ Normal |
| 3 | 89 | Low | 🚨 Apnea detected |
| 4 | 85 | No movement | 🚨 Apnea detected |
| 5 | 92 | High | ✅ Normal |

<!-- Add your dashboard screenshots here:
<p align="center">
  <img src="images/dashboard-normal.png" width="48%" alt="Normal state">
  <img src="images/dashboard-alert.png" width="48%" alt="Alert state">
</p>
-->

---

## 👍 Advantages & ⚠️ Limitations

<table>
<tr>
<td valign="top" width="50%">

### 👍 Advantages
- 💰 Low cost vs. polysomnography
- 🎒 Portable and easy to use at home
- ⏱️ Real-time monitoring and alerts
- 🌐 Remote access for caregivers/doctors
- 🔀 Multi-sensor fusion reduces false alarms

</td>
<td valign="top" width="50%">

### ⚠️ Limitations
- 📍 Needs correct sensor placement
- 🏃 Motion artifacts can cause false alarms
- 📡 Remote features need internet
- 🩺 Limited clinical accuracy
- 🔋 Power use and calibration affect robustness

</td>
</tr>
</table>

---

## 🌍 Applications

| 🏠 Home healthcare | 👴 Elderly care | 😴 Sleep disorder screening |
|:---:|:---:|:---:|
| **🛰️ Remote patient monitoring** | **🔬 Medical research** | **⌚ Wearable health devices** |

---

## 🔮 Future Scope

- [ ] 🎯 Higher-precision sensors for better data quality
- [ ] 🤖 AI / machine-learning to reduce false alarms and predict risk
- [ ] 📱 Mobile & web apps with cloud storage
- [ ] ⌚ Smaller wristband-style wearable
- [ ] 🩺 Telemedicine integration and smart emergency alerts
- [ ] 🔒 Multi-parameter monitoring with strong privacy, security and energy efficiency

---

## 👨‍💻 Team

| Name | Enrollment No. |
|------|----------------|
| **Ranz Ravindra Rathod** | 20231028933244 |
| **Sanika Sanjay Bhoyar** | 20231028933210 |
| **Sayli Pundlik Manapure** | 20231028933212 |
| **Vedant Bharat Deoghare** | 20231028933258 |

🎓 **Guide:** Dr. D. S. Chaudhari, Professor & Head of Department
🏫 Department of Electronics & Telecommunication Engineering, **Government College of Engineering Nagpur**
📜 Submitted to **Rashtrasant Tukadoji Maharaj Nagpur University**

---

## 📚 References

<details>
<summary>Click to expand</summary>

1. S. K. Sharma and A. Verma, "IoT-based sleep apnea monitoring system using SpO₂ and heart rate sensors," *Int. J. Adv. Research in Computer Science*, vol. 10, no. 3, pp. 45-50, 2019.
2. R. Sharma, P. Gupta, and N. Singh, "Sleep apnea detection using machine learning techniques," *IEEE Access*, vol. 8, pp. 108-117, 2020.
3. J. Behar et al., "A review of current sleep screening applications for smartphones," *IEEE J. Biomedical and Health Informatics*, vol. 19, no. 1, pp. 8-23, 2015.
4. T. Penzel et al., "Systematic comparison of different algorithms for apnoea detection based on electrocardiogram recordings," *IEEE Trans. Biomedical Engineering*, vol. 49, no. 7, pp. 1217-1223, 2002.
5. M. Bsoul, H. Minn, and L. Tamil, "Apnea MedAssist: Real-time sleep apnea monitor using single-lead ECG," *IEEE Trans. Information Technology in Biomedicine*, vol. 15, no. 3, pp. 416-427, 2011.
6. A. Kumar and D. Singh, "Design of real-time health monitoring system using ESP32 and cloud computing," *Proc. Int. Conf. Smart Systems and Inventive Technology*, 2021, pp. 234-238.

</details>

---

<div align="center">

⭐ **If you found this project useful, consider giving it a star!** ⭐

Made with ❤️ at Government College of Engineering Nagpur

</div>
