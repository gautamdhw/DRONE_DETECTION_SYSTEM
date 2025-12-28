# Acoustic-Based Drone Detection System 🚁📡

![Status](https://img.shields.io/badge/Status-Completed-success)
![Python](https://img.shields.io/badge/Python-3.11-blue)
![Hardware](https://img.shields.io/badge/Hardware-Raspberry_Pi_5-red)
![License](https://img.shields.io/badge/License-MIT-green)

**Real-Time UAV Identification and Localization using Edge AI**

---

## 📖 Table of Contents

- [About the Project](#-about-the-project)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Hardware Requirements](#-hardware-requirements)
- [Tech Stack](#-tech-stack)
- [Dataset](#-dataset)
- [Installation](#-installation)
- [Usage](#-usage)
- [Results & Performance](#-results--performance)
- [Team & Acknowledgements](#-team--acknowledgements)

---

## 📝 About the Project

Unmanned Aerial Vehicles (UAVs) pose increasing security risks to critical infrastructure and privacy. Traditional detection methods like Radar and Cameras often fail against small plastic drones or in low-light conditions.

**Sky-Watch Tactical** is a low-cost, passive **Acoustic Drone Detection System** designed to monitor airspace in real-time. It leverages a **Raspberry Pi 5** and a **ReSpeaker 4-Mic Array** to listen for the unique audio signatures of drone motors. Using a lightweight **Random Forest** machine learning model, the system detects drones and triangulates their **Direction of Arrival (DOA)** instantly, all while operating completely offline at the edge.

---

## ✨ Key Features

- **🌲 Edge AI Core:** Optimized Random Forest classifier achieving **~96% accuracy** with sub-350ms latency.
- **🧭 Real-Time Localization:** Triangulates sound source angle (0°-360°) using Time Difference of Arrival (TDOA) via the 4-mic array.
- **🔇 Intelligent Noise Filtering:** Distinguishes drones from wind, traffic, and human speech using **MFCCs** and **Delta features**.
- **🖥️ Tactical Dashboard:** Standalone Python GUI that acts like a radar for immediate situational awareness (Red/Green status).
- **🔒 Privacy-First:** Runs entirely offline (no cloud dependency), ensuring data security.
- **⚡ Automatic Gain Control (AGC):** Dynamically adjusts microphone sensitivity to detect distant targets.

---

## 🏗 System Architecture

The system follows a modular pipeline from data acquisition to visualization:

1.  **Audio Capture:** 6-channel raw audio input via ReSpeaker Mic Array.
2.  **Preprocessing:** Signal cleaning and digital AGC to boost faint signals.
3.  **Feature Extraction:** `Librosa` extracts MFCCs, Spectral Contrast, Chroma, and Zero-Crossing Rate.
4.  **Inference Engine:** Random Forest model classifies audio chunks as "Drone" or "Noise".
5.  **Localization:** DOA algorithm calculates the angle of arrival if a drone is detected.
6.  **Visualization:** Updates the Radar GUI with target position and confidence levels.

---

## 🛠 Hardware Requirements

To replicate this project, you will need the following components:

- **Single Board Computer:** Raspberry Pi 5 (8GB RAM recommended).
- **Microphone Array:** Seeed Studio ReSpeaker 4-Mic Array (USB).
- **Power Supply:** USB-C PD 27W Power Supply (Critical for stable Pi 5 performance under load).
- **Cooling:** Raspberry Pi Active Cooler.
- **Display:** Any HDMI Monitor (for the Dashboard).
- **Storage:** High-speed MicroSD Card (32GB+).

---

## 💻 Tech Stack

- **Language:** Python 3.11
- **Machine Learning:** Scikit-learn, Joblib
- **Audio Processing:** Librosa, NumPy, PyAudio, SciPy
- **Hardware Interface:** Seeed-Voicecard Drivers
- **Visualization:** Matplotlib (Animation API), Tkinter

---

## 📊 Dataset

We curated a custom dataset containing real-world audio of commercial quadcopters in various flight scenarios (hovering, fly-bys, take-offs) and diverse environmental noise.

🔗 **[Download Dataset on Kaggle](https://www.kaggle.com/datasets/gautamdhawan55/merged-drone)**

**Dataset Structure:**

- `drone/`: 148+ samples of UAV motor sounds.
- `noise/`: 125+ samples of wind, traffic, and silence.

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone [https://github.com/your-username/acoustic-drone-detection.git](https://github.com/your-username/acoustic-drone-detection.git)
cd acoustic-drone-detection
'''

```
