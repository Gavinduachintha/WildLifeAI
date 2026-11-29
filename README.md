<div align="center">

# 🐾 WildLifeAI

### Edge-based camera detection with GPS and LoRa alerts

A Raspberry Pi prototype that watches a camera feed, detects people with YOLO, and can send an alert over an SX1278 LoRa radio.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi-C51A4A?logo=raspberrypi&logoColor=white)
![Vision](https://img.shields.io/badge/Computer%20Vision-YOLOv8-8A2BE2)
![Status](https://img.shields.io/badge/Project-prototype-orange)

</div>

---

## 🌿 What is WildLifeAI?

WildLifeAI is an experimental, on-device computer-vision and alerting project for a Raspberry Pi. It combines a Pi Camera, the Ultralytics YOLO model, GPS input, and an SX1278 LoRa radio to demonstrate how a remote camera can report detections without relying on a network connection.

**Current detection behavior:** the main program detects the COCO **person** class. Despite the project name, the checked-in model and code do not currently identify wildlife species.

## ✨ What it does

- Captures frames from a Raspberry Pi camera and runs YOLO inference locally.
- Displays annotated frames and GPS-fix status in an OpenCV window.
- Reads NMEA GPS data from `/dev/serial0` in a background thread.
- Sends a `PERSON DETECTED` message over an SX1278 LoRa radio, with an eight-second cooldown.
- Includes smaller camera, detector, and GPS test scripts for checking individual components.

> **Prototype note:** `Main.py` currently formats the outgoing coordinates from hard-coded values, even though it reads GPS data. Replace those values with the live GPS fields before relying on transmitted locations. Hardware access, camera display, and radio transmission also require a compatible Raspberry Pi setup.

## 🧰 Tech stack

| Area | Technology |
| --- | --- |
| Runtime | Python 3, Raspberry Pi OS |
| Object detection | Ultralytics YOLO (`yolov8n.pt`) |
| Camera and image display | Raspberry Pi Camera Module / Picamera2, OpenCV |
| Positioning | Serial NMEA GPS, `pyserial`, `pynmea2` |
| Radio and hardware I/O | SX1278 LoRa, SPI (`spidev`), GPIO (`lgpio`) |

## 🔌 Hardware

- Raspberry Pi with Raspberry Pi OS (64-bit recommended)
- Raspberry Pi Camera Module supported by Picamera2
- SX1278 LoRa module connected over SPI, with reset and DIO0 GPIO pins
- GPS receiver connected to the Pi serial port (needed for GPS features)
- Appropriate power, wiring, and antenna for the radio module

Enable the camera, SPI, and serial interfaces in Raspberry Pi OS before running the hardware scripts. Check your module's pinout and use radio frequencies only where permitted by local regulations.

## 🚀 Setup

### 1. Install Raspberry Pi OS packages

Picamera2 and the camera stack are provided by Raspberry Pi OS rather than PyPI. Install the system packages first:

```bash
sudo apt update
sudo apt install -y python3-full python3-venv python3-picamera2 python3-libcamera python3-lgpio python3-spidev
```

If a package name is unavailable for your Raspberry Pi OS release, consult its Picamera2 installation guide and install the equivalent OS package. Do not try to install Picamera2 with `pip`.

### 2. Clone the repository

```bash
git clone https://github.com/Gavinduachintha/WildLifeAI.git
cd WildLifeAI
```

### 3. Create and activate a virtual environment

Use `--system-site-packages` so the virtual environment can access the OS-installed Picamera2 and Raspberry Pi hardware libraries:

```bash
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
```

On Windows, activation is `.venv\Scripts\activate`, but the camera, GPIO, and SPI programs require Raspberry Pi OS hardware to run.

### 4. Install Python dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The repository includes `yolov8n.pt`; Ultralytics may also download model assets on first run. If PyTorch is unavailable for your Python/Raspberry Pi OS combination, install a compatible Raspberry Pi build of PyTorch before installing or running Ultralytics.

## ▶️ Run

With the virtual environment active and the camera/SPI/GPIO hardware connected:

```bash
python Main.py
```

Press **`q`** in the OpenCV window to quit. The individual scripts can be run separately for component checks:

```bash
python detect1.py   # Camera + YOLO detection
python detect2.py   # Camera + YOLO + LoRa alert
python gps_test.py  # GPS serial/NMEA test
python camera1.py   # Camera preview
```

## 📁 Project files

| File | Purpose |
| --- | --- |
| `Main.py` | Combines person detection, GPS reading, and LoRa alerts |
| `detect1.py` | Camera-based YOLO detection preview |
| `detect2.py` | YOLO detection with LoRa alerts |
| `camera1.py`, `cam2.py`, `cam3.py` | Camera and YOLO camera experiments |
| `gps_test.py` | Reads and prints GPS fix information |
| `yolov8n.pt` | YOLOv8 nano model weights |
| `requirements.txt` | Python package dependencies |

## ⚠️ Limitations

This is a hardware-dependent prototype, not a production wildlife-monitoring system. Detection is currently person-only; validate the hardware wiring, GPS fix, model performance, and LoRa link in your environment. The main script opens a desktop OpenCV display and is not configured for headless operation.
