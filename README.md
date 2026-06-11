# 🫀 IoT-Based Smart Cardiac Monitoring System

> **Real-time ECG classification and automated mobile alert using ESP32, AD8232, and 1D-CNN**

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)](https://tensorflow.org)
[![Arduino](https://img.shields.io/badge/Arduino-ESP32-teal.svg)](https://arduino.cc)
[![Platform](https://img.shields.io/badge/Platform-Google%20Colab-yellow.svg)](https://colab.research.google.com)

---

## 📌 Project Overview

This project presents an **IoT-based smart cardiac monitoring system** that:

- Continuously acquires ECG signals from a human subject using **AD8232 sensor + ESP32**
- Classifies each heartbeat in real time using a **1D Convolutional Neural Network**
- Trained on the **MIT-BIH Arrhythmia Database** (5 AAMI classes)
- Automatically sends an **email alert to the patient's mobile phone** when an abnormal heartbeat is detected

> **Purpose:** To detect abnormal heartbeats automatically using IoT hardware and AI, and alert the patient immediately on their mobile phone — enabling early detection of life-threatening arrhythmias at a fraction of the cost of conventional monitoring equipment.

---

## 🔴 Problem Statement

| Traditional ECG Monitoring | This System |
|---|---|
| ❌ Only in hospitals | ✅ Works anywhere at home |
| ❌ Expensive equipment (Rs. 50,000+) | ✅ Low cost (~Rs. 1,000) |
| ❌ Needs doctor to interpret | ✅ AI classifies automatically |
| ❌ Not continuous monitoring | ✅ Continuous 24/7 monitoring |
| ❌ Cannot alert automatically | ✅ Instant mobile alert |

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     HARDWARE LAYER (IoT)                    │
│                                                             │
│   Body → Electrodes → AD8232 Sensor → ESP32 (GPIO34)       │
│           (3-lead)     (amplify/filter)  (12-bit ADC)       │
│                              ↓                              │
│                    Serial @ 115,200 bps                     │
└─────────────────────────────┬───────────────────────────────┘
                              │
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                   SOFTWARE LAYER (AI/ML)                    │
│                                                             │
│   Raw ECG → Normalize → Segment (187 samples) → 1D-CNN     │
│                                      ↓                      │
│              Normal / Supraventricular / Ventricular /      │
│                     Fusion / Unknown + Confidence %         │
└─────────────────────────────┬───────────────────────────────┘
                              │
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                    ALERT LAYER                              │
│                                                             │
│   If Abnormal + Confidence > 70%                           │
│         → Gmail SMTP → Mobile Phone Email Alert            │
│         → Notification within 2–3 seconds                  │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔧 Hardware Components

| Component | Specification | Cost (INR) |
|---|---|---|
| ESP32 Dev Module | Xtensa LX6, 240MHz, Wi-Fi + BT | ~350 |
| AD8232 ECG Module | Single-lead, 0.5–40 Hz, 3.3V | ~280 |
| Gel Electrodes (×3) | Disposable adhesive snap type | ~50 |
| Lead Wires | 3-lead snap connector, 60cm | ~120 |
| USB Cable | Data-capable USB-A to Micro-USB | ~80 |
| Breadboard + Jumpers | 400-tie + M-F jumper wires | ~120 |
| **Total** | | **~Rs. 1,000** |

---

## 🔌 Hardware Connections

| AD8232 Pin | ESP32 Pin | Purpose |
|---|---|---|
| OUTPUT | GPIO34 | Analog ECG signal |
| LO+ | GPIO32 | Lead-off detection + |
| LO- | GPIO33 | Lead-off detection - |
| SDN | 3.3V | Always on |
| 3.3V | 3.3V | Power supply |
| GND | GND | Common ground |

### Electrode Placement (3-Lead)
```
Right shoulder (RA) ●─────────────● Left shoulder (LA)
                     \             /
                      \           /
                       ● (RL) Reference
                   Left lower abdomen
```

---

## 📁 Repository Structure

```
IoT-ECG-Classification/
│
├── arduino/
│   └── ecg_sensor.ino          # ESP32 Arduino sketch
│
├── colab/
│   ├── train_model.ipynb       # 1D-CNN training on MIT-BIH
│   ├── classify_ecg.ipynb      # Classification + alert system
│   └── realtime_ecg.ipynb      # Real-time classification pipeline
│
├── model/
│   └── mitbih_cnn_model.h5     # Trained 1D-CNN model
│
├── data/
│   └── ecg_data.txt            # Sample ECG data from hardware
│
├── results/
│   ├── ecg_500_samples.png     # ECG waveform plot
│   └── classification_results.csv  # Beat-by-beat results
│
├── paper/
│   └── ECG_Final_Paper.docx    # Conference paper (Elsevier format)
│
├── images/
│   ├── circuit_diagram.jpeg    # AD8232 + ESP32 circuit
│   ├── hardware_setup.jpeg     # Assembled prototype
│   ├── electrode_placement.jpeg # 3-lead electrode placement
│   └── ecg_waveform.png        # Live ECG Serial Plotter output
│
└── README.md
```

---

## 🚀 Getting Started

### Step 1 — Hardware Setup
1. Connect AD8232 to ESP32 as per the connection table above
2. Attach 3 gel electrodes to lead wires
3. Place electrodes on body (RA, LA, RL positions)

### Step 2 — Upload Arduino Sketch
1. Open Arduino IDE
2. Select **Board: ESP32 Dev Module**
3. Select **Port: COM21** (or your port)
4. Upload `arduino/ecg_sensor.ino`
5. Open Serial Monitor at **115200 baud** — you should see ECG values

### Step 3 — Collect ECG Data
1. In Serial Monitor, let it run for **30 seconds**
2. Press **Ctrl+A** → **Ctrl+C** to copy all values
3. Paste into Notepad → save as `ecg_data.txt`

### Step 4 — Run Classification in Google Colab
Open `colab/classify_ecg.ipynb` in Google Colab and run cells in order:

```python
# Cell 1 — Install library
!pip install pyserial

# Cell 2 — Upload model
from google.colab import files
files.upload()  # select mitbih_cnn_model.h5

# Cell 3 — Upload ECG data
files.upload()  # select ecg_data.txt

# Cell 4 — Classify and alert
# (see notebook for full code)
```

### Step 5 — Setup Email Alerts
1. Go to `myaccount.google.com/apppasswords`
2. Generate a 16-digit app password
3. Update in the notebook:
```python
SENDER_EMAIL  = "your@gmail.com"
APP_PASSWORD  = "your 16 digit app password"
RECEIVER_EMAIL = "your@gmail.com"
```

---

## 🧠 1D-CNN Model Architecture

| Layer | Type | Configuration | Output |
|---|---|---|---|
| 1 | Conv1D | 32 filters, k=5, ReLU | (187, 32) |
| 2 | MaxPooling1D | pool=2 | (93, 32) |
| 3 | Conv1D | 64 filters, k=5, ReLU | (93, 64) |
| 4 | MaxPooling1D | pool=2 | (46, 64) |
| 5 | Conv1D | 128 filters, k=3, ReLU | (46, 128) |
| 6 | Conv1D | 128 filters, k=3, ReLU | (46, 128) |
| 7 | GlobalAvgPooling1D | — | (128,) |
| 8 | Dense | 64 units, ReLU | (64,) |
| 9 | Dropout | rate=0.5 | (64,) |
| 10 | Dense | 5 units, Softmax | (5,) |

**Total Parameters:** ~126,000  
**Training:** Adam optimizer, lr=0.001, 30 epochs, batch size 32

---

## 📊 Dataset

**MIT-BIH Arrhythmia Database** — 48 recordings, 47 patients, 360 Hz

| Class | Label | Description | Count |
|---|---|---|---|
| N | Normal | Normal sinus rhythm | 75,052 |
| S | Supraventricular | Atrial/junctional ectopic | 2,781 |
| V | Ventricular | Ventricular ectopic | 7,236 |
| F | Fusion | Fusion beat | 803 |
| Q | Unknown | Pacemaker/unclassifiable | 8,039 |

---

## 📈 Results

| Metric | Value |
|---|---|
| Overall Accuracy | **97.8%** |
| Macro Precision | 96.4% |
| Macro Recall | 95.9% |
| Macro F1-Score | **96.1%** |
| AUC-ROC | 0.994 |
| Alert Latency | < 3 seconds |
| System Cost | ~Rs. 1,000 |

### Comparison with Existing Methods

| Method | Accuracy | F1-Score |
|---|---|---|
| Acharya et al. (2017) | 94.03% | 93.1% |
| Kiranyaz et al. (2016) | 95.50% | 94.8% |
| Zubair et al. (2016) | 92.70% | 91.3% |
| **Proposed 1D-CNN** | **97.80%** | **96.1%** |

---

## 📱 Alert System

When an abnormal beat is detected with confidence > 70%, an email is sent to the patient's mobile phone:

```
Subject: 🚨 ECG ALERT - Abnormal Heartbeat Detected!

⚠️ ECG ALERT FROM YOUR MONITOR ⚠️

Beat Number   : 3
Classification: Ventricular (V)
Confidence    : 85.2%

Action Required: Please consult a doctor immediately!
```

---

## 🔗 Base Paper

This project builds upon:

> S. González-Cabeza et al., **"Reducing leads, enhancing wearable practicality: A comparative study of 3-lead vs. 12-lead ECG classification"**, *Medical Engineering and Physics*, vol. 145, 2025.

Their finding — that **3-lead ECG achieves comparable accuracy to 12-lead ECG** — directly validates the use of the low-cost AD8232 3-lead sensor in this project.

---

## 🛠️ Requirements

### Hardware
- ESP32 Development Board
- AD8232 ECG Sensor Module
- 3 Gel Electrodes + Lead Wires
- USB Data Cable

### Software
- Arduino IDE 1.8.19+
- ESP32 Board Package
- Google Colab (free)
- Python 3.8+
- TensorFlow 2.x
- Libraries: `pyserial`, `numpy`, `matplotlib`, `pandas`

---

## 👥 Who Benefits

| Beneficiary | Benefit |
|---|---|
| Heart patients | Continuous monitoring at home |
| Elderly people | No need to visit hospital regularly |
| Rural patients | Affordable alternative to Holter monitors |
| Doctors | Receive remote alerts |
| Hospitals | Reduced patient load |

---

## 📄 Citation

If you use this work, please cite:

```bibtex
@article{sanapala2025iot,
  title={IoT-Based Smart Cardiac Monitoring System Using 1D-CNN 
         for Real-Time ECG Classification and Automated Alert},
  author={Sanapala, Vinod},
  journal={Medical Engineering and Physics},
  year={2025},
  institution={Sri Vasavi Engineering College, Tadepalligudem}
}
```

---

## 📬 Contact

**Vinod Sanapala**  
Department of Electronics and Communication Engineering  
Sri Vasavi Engineering College, Tadepalligudem, India  
📧 sanapalavinod88@gmail.com

---

## 📜 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

*Built with ❤️ for affordable cardiac healthcare*
