 <div align="center">

# 🐾 WildLifeAI

### Edge-AI Powered Monitoring with GPS and LoRa Communication

An experimental Raspberry Pi-based edge-AI system for real-time human detection and remote alerting using computer vision, GPS positioning, and LoRa communication.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi-C51A4A?logo=raspberrypi&logoColor=white)
![Vision](https://img.shields.io/badge/Computer%20Vision-YOLOv8-8A2BE2)
![Inference](https://img.shields.io/badge/Inference-NCNN-00A98F)
![Communication](https://img.shields.io/badge/Communication-LoRa-orange)
![Status](https://img.shields.io/badge/Project-Prototype-orange)

</div>

---

## 🌿 Overview

WildLifeAI is an experimental edge-AI monitoring system built around the Raspberry Pi 5. It combines real-time computer vision, GPS positioning, and long-range LoRa communication to demonstrate remote monitoring without depending on conventional internet connectivity.

The system uses a Raspberry Pi Camera to capture images, a YOLOv8n object detection model to identify people, a GPS receiver to obtain geographical coordinates, and an SX1278 LoRa module to transmit detection alerts to a remote receiver.

By performing inference locally, WildLifeAI aims to provide a lightweight monitoring solution for remote environments where network connectivity is limited or unavailable.

**Current detection capability:** The system uses the COCO-pretrained YOLOv8n model and currently focuses on detecting the `person` class. Wildlife-species classification and dedicated threat recognition are not yet implemented.

## ✨ Features

- **Edge AI Inference:** Runs YOLOv8n locally on the Raspberry Pi.
- **NCNN Optimization:** Supports an exported NCNN model for lightweight inference on ARM-based hardware.
- **Real-time Detection:** Identifies people and generates bounding-box annotations.
- **GPS Positioning:** Reads geographical coordinates from an NMEA-compatible GPS receiver.
- **LoRa Communication:** Transmits detection alerts through an SX1278 LoRa radio.
- **Offline Operation:** Core detection and alert transmission do not require an internet connection.
- **Camera Integration:** Uses Raspberry Pi Camera Module with Picamera2 and OpenCV.
- **Modular Testing:** Includes individual scripts for camera, detection, and GPS testing.

## 🧠 AI and Inference

WildLifeAI uses the Ultralytics YOLOv8n model for object detection.

Two inference approaches have been explored:

| Component | Technology |
|---|---|
| Detection model | YOLOv8n |
| Original model format | PyTorch (`.pt`) |
| Optimized deployment format | NCNN |
| Inference framework | Ultralytics |
| Image processing | OpenCV |

### NCNN Deployment

The YOLOv8n model was exported to NCNN format to improve inference efficiency on the Raspberry Pi 5.

The exported model consists of:

- `model.ncnn.bin` – Model weights.
- `model.ncnn.param` – Network architecture and parameters.
- `metadata.yaml` – Model metadata.

### Performance Benchmark

An initial local-video inference benchmark on the Raspberry Pi 5 (2 GB) produced the following results:

| Configuration | Approximate FPS |
|---|---:|
| YOLOv8n PyTorch | 3 FPS |
| YOLOv8n NCNN | 20 FPS |

The NCNN benchmark used a 320 × 320 inference input.

These are preliminary measurements rather than controlled benchmarks. Actual performance depends on input resolution, CPU temperature, workload, and processing overhead.

## 🔌 Hardware Requirements

| Component | Description |
|---|---|
| Main processor | Raspberry Pi 5 (2 GB RAM) |
| Camera | Raspberry Pi Camera Module 3 NoIR Wide |
| AI model | YOLOv8n |
| Radio module | SX1278 LoRa |
| GPS receiver | NEO-6M GPS module |
| Communication | LoRa over SPI |
| Power | Battery-based power system |

Additional hardware:
- Compatible antennas for LoRa communication.
- GPS antenna.
- Appropriate power regulation.
- Enclosure and mounting hardware for field deployment.

## 🧰 Software Stack

| Area | Technology |
|---|---|
| Operating system | Raspberry Pi OS 64-bit |
| Programming language | Python |
| Object detection | Ultralytics YOLOv8 |
| Inference optimization | NCNN |
| Image processing | OpenCV |
| Camera interface | Picamera2 |
| GPS communication | PySerial, pynmea2 |
| LoRa communication | SX1278 |
| SPI interface | spidev |
| GPIO interface | lgpio |

## 🚀 Installation and Setup

### 1. Install Raspberry Pi OS packages

```bash
sudo apt update

sudo apt install -y \
python3-full \
python3-venv \
python3-picamera2 \
python3-libcamera \
python3-lgpio \
python3-spidev \
unzip
```

### 2. Clone the repository

```bash
git clone https://github.com/Gavinduachintha/WildLifeAI.git

cd WildLifeAI
```

### 3. Create a virtual environment

Use `--system-site-packages` to access the Raspberry Pi OS camera and hardware libraries.

```bash
python3 -m venv --system-site-packages .venv

source .venv/bin/activate
```

### 4. Install Python dependencies

```bash
python -m pip install --upgrade pip

python -m pip install -r requirements.txt

python -m pip install ultralytics ncnn
```

Install a compatible OpenCV package if it is not already included in the dependencies.

**Note:** PyTorch may still be installed as an Ultralytics dependency, even when using NCNN for inference. The NCNN runtime handles the exported model's inference.

### 5. Configure the NCNN model

Place the exported NCNN model directory inside the project:

```text
WildLifeAI/
│
├── yolov8n_ncnn_model/
│   ├── model.ncnn.bin
│   ├── model.ncnn.param
│   └── metadata.yaml
│
└── ...
```

If you downloaded the model as a ZIP archive:

```bash
unzip yolov8n_ncnn_model.zip
```

Load the NCNN model in Python using:

```python
from ultralytics import YOLO

model = YOLO("yolov8n_ncnn_model")
```

For NCNN-based deployment, the application's detection scripts must load this exported model directory instead of `yolov8n.pt`.

## ▶️ Running the Application

With the virtual environment activated and the hardware configured:

```bash
python Main.py
```

The individual scripts can be executed for component testing:

```bash
python detect1.py   # Camera and YOLO detection
python detect2.py   # Detection with LoRa alerts
python gps_test.py  # GPS serial/NMEA testing
python camera1.py   # Camera preview
```

The scripts currently use the hardware and model configurations implemented in their respective source files. Ensure the NCNN model is selected in the application scripts before expecting NCNN performance.

## 📁 Project Structure

| File / Directory | Description |
|---|---|
| `Main.py` | Main application integrating detection, GPS, and LoRa |
| `detect1.py` | Camera-based object detection |
| `detect2.py` | Object detection with LoRa alert functionality |
| `camera1.py` | Camera preview |
| `cam2.py`, `cam3.py` | Camera and detection experiments |
| `gps_test.py` | GPS receiver testing |
| `yolov8n.pt` | Original YOLOv8n model |
| `yolov8n_ncnn_model/` | Exported NCNN model |
| `requirements.txt` | Python dependencies |

## 📡 Communication Architecture

The system uses LoRa communication to transmit detection alerts from the remote monitoring unit to a receiver.

The intended communication flow is:

```text
Raspberry Pi Camera
        |
        v
  Image Acquisition
        |
        v
   YOLOv8n / NCNN
        |
        v
   Person Detection
        |
        +-------- GPS Receiver
        |               |
        |               v
        |         GPS Coordinates
        |               |
        +-------+-------+
                |
                v
        Detection Alert
                |
                v
          SX1278 LoRa
                |
                v
         Remote Receiver
```

The alerting system is designed to communicate detection events and geographical information without relying on an internet connection.

## ⚠️ Current Limitations

- Detection currently focuses on the COCO `person` class.
- Wildlife-species classification has not yet been implemented.
- The NCNN performance benchmark is separate from the complete hardware application.
- Live GPS coordinates must be used in the outgoing LoRa message; hard-coded coordinates in the main application must be replaced.
- The system requires a valid GPS fix for reliable geographical positioning.
- Detection accuracy and performance need further validation under outdoor lighting and environmental conditions.
- The current application uses an OpenCV display and is not configured for fully headless operation.
- The prototype is not yet a waterproof, production-ready outdoor monitoring device.

## 🎯 Project Objective

WildLifeAI explores the use of edge computing, computer vision, and long-range wireless communication for remote environmental monitoring.

The project demonstrates how AI inference can be performed locally on resource-constrained hardware and how detection events can be communicated over LoRa without conventional network infrastructure.

---

<div align="center">

**Built with Python, Raspberry Pi, Edge AI, and LoRa.**

</div>
