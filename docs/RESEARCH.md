# Research Documentation

**Precision Agriculture: Rice Disease Detection & Soil Health Monitoring**

| Field | Details |
|-------|---------|
| **Researcher** | Gaurav Phadale |
| **Faculty Mentor** | Dr. Soni Sweta, MPSTME, NMIMS University, Mumbai |
| **Institution** | NMIMS University, Mumbai, Maharashtra |
| **Domain** | Precision Agriculture · Computer Vision · IoT · Cyber-Physical Systems |
| **GitHub** | https://github.com/gauravgoodreads/precision-agri-ml-iot |

---

## Abstract

This research presents an integrated precision agriculture platform combining **deep learning-based rice leaf disease classification** with **ESP32-driven real-time soil health monitoring**. A curated dataset of **11,420 images** across **10 disease classes** was used to benchmark **13 CNN architectures**, achieving **97.50% ensemble accuracy** (F1: 0.98). The production system deploys **EfficientNet-B4** at **97.13% accuracy** via a Flask web platform, coupled with an ESP32 IoT node streaming **7-channel soil telemetry** (NPK, pH, moisture, temperature, humidity) every 5 seconds. The unified **Rice Helper** dashboard delivers disease predictions with treatment recommendations and live nutrient advisory for farmer decision support.

---

## 1. Problem Statement

Rice farmers in India and South Asia rely on visual inspection and delayed expert visits for disease diagnosis. Misidentification leads to incorrect pesticide application, yield loss, and unnecessary fertiliser expenditure. Existing tools rarely combine **leaf disease AI** with **live soil nutrient data** in a single farmer-facing platform.

**Research question:** Can a low-cost ESP32 IoT node and transfer-learning CNN classifier be integrated into a unified web platform that provides real-time disease diagnosis and soil health advisory for rice cultivation?

---

## 2. Objectives

1. Curate and standardise a 10-class rice leaf disease image dataset (11,420 images)
2. Benchmark 13 CNN architectures and construct an ensemble model
3. Deploy EfficientNet-B4 for production web inference
4. Build an ESP32 firmware pipeline for NPK/pH/moisture/environmental sensing
5. Integrate disease AI + soil IoT into a single Flask farmer dashboard
6. Provide class-specific treatment and nutrient recommendations

---

## 3. Methodology

### 3.1 Machine Learning

- **Transfer learning** on ImageNet-pretrained backbones
- **13 architectures evaluated:** Ensemble, DenseNet201, DenseNet121, EfficientNet-B4, GoogLeNet, Xception, MobileNetV3-Large, InceptionV3, ResNet50, AlexNet, VGG19, ShuffleNet, SqueezeNet, LeNet-5
- **Loss:** CrossEntropyLoss | **Metrics:** Accuracy, Precision, Recall, F1, Confusion Matrix
- **Deployment model:** EfficientNet-B4 (380×380 input, `best_efficientnet_b4.pth`)

### 3.2 IoT Integration

- **ESP32 DevKit** with Modbus RS485 NPK sensor, capacitive moisture probe, analog pH sensor, DHT22
- Firmware posts JSON to Flask `/api/ingest` every 5 seconds
- SQLite persistence with live Chart.js dashboard

### 3.3 Web Platform

- Flask + Jinja2 + SQLAlchemy
- Modules: disease upload, soil monitoring, nutrient analysis, user authentication
- Rule-based treatment database (10 diseases) and NPK/pH advisory engine

---

## 4. Results

| Model | Accuracy | F1 |
|-------|----------|-----|
| **Ensemble** | **97.50%** | **0.98** |
| DenseNet201 | 97.20% | 0.99 |
| EfficientNet-B4 (deployed) | 97.13% | 0.97 |
| MobileNetV3-Large | 96.73% | 0.96 |

| System | Metric |
|--------|--------|
| Dataset | 11,420 images, 10 classes, 480×640 px |
| IoT channels | 7 sensors, 5-second interval |
| API endpoints | 15+ routes |
| Treatment DB | 10 disease advisories |

Full metrics, flowcharts, and architecture diagrams: see [DATASET.md](DATASET.md).

---

## 5. Deliverables

- [x] Curated 10-class rice disease dataset (11,420 images)
- [x] 13-model comparative benchmarking report
- [x] Trained EfficientNet-B4 deployment weights
- [x] ESP32 firmware (`esp/esp.ino`)
- [x] Flask web dashboard (Rice Helper)
- [x] Disease treatment recommendation engine
- [x] NPK/pH nutrient advisory module
- [x] Live soil telemetry with Chart.js visualisation

---

## 6. Author

**Gaurav Phadale**  
MPSTME, NMIMS University, Mumbai  
Supervised by **Dr. Soni Sweta**
