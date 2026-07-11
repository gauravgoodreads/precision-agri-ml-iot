# Precision Agriculture: Rice Disease Detection & Soil Health Monitoring

**Integrated Deep Learning + ESP32 IoT platform for automated rice leaf disease classification and real-time soil nutrient monitoring.**

| | |
|---|---|
| **Researcher** | Gaurav Phadale |
| **Faculty Mentor** | Dr. Soni Sweta, MPSTME, NMIMS University, Mumbai |
| **Institution** | NMIMS University |
| **Platform** | Rice Helper |

---

## Overview

This research project combines **computer vision-based rice disease detection** (10 classes, 11,420 images) with **ESP32-driven real-time soil sensing** (NPK, pH, moisture, temperature, humidity) and a **Flask web dashboard** for integrated farmer advisory.

A comparative study of **13 CNN architectures** produced an **ensemble model at 97.50% accuracy** (F1: 0.98). Production deployment uses **EfficientNet-B4 at 97.13%** for fast web inference.

---

## Key Results

| Model | Accuracy | F1 Score |
|-------|----------|----------|
| Ensemble Model | **97.50%** | **0.98** |
| DenseNet201 | 97.20% | 0.99 |
| EfficientNet-B4 ★ | 97.13% | 0.97 |
| MobileNetV3-Large | 96.73% | 0.96 |

| System | Metric |
|--------|--------|
| Dataset | 11,420 rice leaf images · 10 classes · 480×640 px |
| IoT | ESP32 + NPK / pH / moisture / DHT22 · 5s interval |
| Backend | Flask REST API + SQLite |
| Disease classes | 10 (bacterial, fungal, viral, pest, healthy) |

---

## Features

- Rice leaf disease detection across **10 classes** with ensemble deep learning
- ESP32 DevKit integration with **NPK, pH, DHT22, and moisture sensors**
- Comparative evaluation of **13 CNN architectures**
- Flask web dashboard with disease predictions and live soil nutrient reports
- Treatment and fertiliser recommendations for all 10 disease classes
- Real-time Chart.js soil telemetry dashboard

---

## Documentation

| Document | Description |
|----------|-------------|
| [docs/DATASET.md](docs/DATASET.md) | Full dataset documentation — sources, curation pipeline, class taxonomy, splits |
| [docs/RESEARCH.md](docs/RESEARCH.md) | Research abstract, methodology, results, and deliverables |

---

## Quick Start

```bash
git clone https://github.com/gauravgoodreads/precision-agri-ml-iot.git
cd precision-agri-ml-iot
pip install -r requirements.txt
python app.py
# → http://localhost:8000
```

### ESP32 Setup

1. Open `esp/esp.ino` in Arduino IDE
2. Install: `ModbusMaster`, `DHT sensor library`, `Adafruit Unified Sensor`
3. Set WiFi credentials and server IP (`SERVER_HOST`)
4. Upload to ESP32 — verify serial monitor shows HTTP 200 on `/api/ingest`

---

## Project Structure

```
precision-agri-ml-iot/
├── app.py                  # Flask application (15+ routes)
├── predict.py              # EfficientNet-B4 inference
├── models.py               # User + SensorReading database models
├── nutrients.py            # NPK/pH advisory engine
├── disease_solutions.py    # 10-class treatment database
├── esp/esp.ino             # ESP32 firmware
├── docs/
│   ├── DATASET.md          # Dataset curation & class taxonomy
│   └── RESEARCH.md         # Research methodology & results
└── templates/              # Web dashboard (Rice Helper)
```

---

## Author

**Gaurav Phadale** — MPSTME, NMIMS University, Mumbai  
Faculty Mentor: **Dr. Soni Sweta**

---

## Related Research

- [Flood Detection IVP](https://github.com/gauravgoodreads/Flood-Detection-IVP)
- [Plant Disease Detection — MobileNetV2](https://github.com/gauravgoodreads/plant-disease-detection-mobilenetv2)
- [Lightweight Plant Disease Detector](https://github.com/gauravgoodreads/lightweight-plant-disease-detector)
