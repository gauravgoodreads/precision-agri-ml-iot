# Dataset Documentation

**Project:** Precision Agriculture — Rice Disease Detection & Soil Health Monitoring  
**Researcher:** Gaurav Phadale  
**Faculty Mentor:** Dr. Soni Sweta, MPSTME, NMIMS University, Mumbai  
**Institution:** NMIMS University  

---

## 1. Overview

This research uses a curated rice leaf disease image dataset of **11,420 labelled photographs** distributed across **10 disease and health classes**. Images were collected, harmonised, and preprocessed as part of an integrated precision agriculture study combining computer vision disease classification with ESP32-based soil health monitoring.

The dataset supports transfer-learning experiments across 13 CNN architectures and production deployment of an EfficientNet-B4 classifier at **97.13% accuracy** (ensemble benchmark: **97.50%**).

---

## 2. Dataset Summary

| Property | Value |
|----------|-------|
| **Total images** | 11,420 |
| **Number of classes** | 10 |
| **Image format** | JPEG (.jpg) |
| **Standardised resolution** | 480 × 640 pixels |
| **Colour space** | RGB |
| **Label type** | Single class per image (folder-based annotation) |
| **Approx. images per class** | ~1,142 (balanced) |
| **Train / Val / Test split** | 70% / 15% / 15% (stratified) |
| **Primary use** | Multi-class rice leaf disease classification |

---

## 3. Class Taxonomy

| # | Folder Label | Disease / Condition | Pathogen / Cause | Category |
|---|--------------|---------------------|------------------|----------|
| 1 | `bacterial_leaf_blight` | Bacterial Leaf Blight | *Xanthomonas oryzae pv. oryzae* | Bacterial |
| 2 | `bacterial_leaf_streak` | Bacterial Leaf Streak | *X. oryzae pv. oryzicola* | Bacterial |
| 3 | `bacterial_panicle_blight` | Bacterial Panicle Blight | *Burkholderia glumae* | Bacterial |
| 4 | `blast` | Rice Blast | *Magnaporthe oryzae* | Fungal |
| 5 | `brown_spot` | Brown Spot | *Bipolaris oryzae* (Cochliobolus miyabeanus) | Fungal |
| 6 | `dead_heart` | Dead Heart | Yellow stem borer (*Scirpophaga incertulas*) | Pest damage |
| 7 | `downy_mildew` | Downy Mildew | *Sclerophthora macrospora* | Fungal |
| 8 | `hispa` | Rice Hispa | *Dicladispa armigera* | Pest |
| 9 | `normal` | Healthy Leaf | No disease | Control |
| 10 | `tungro` | Tungro Disease | Rice tungro bacilliform virus (RTBV) + RTSV | Viral |

---

## 4. Data Collection & Curation Pipeline

### 4.1 Source Strategy

Images were assembled through a **structured multi-source curation pipeline** under faculty supervision at NMIMS University. The objective was to build a single harmonised dataset covering the most economically significant rice leaf diseases in South and Southeast Asian paddy cultivation.

**Primary open-access sources consulted:**

| Source Type | Description |
|-------------|-------------|
| **Kaggle — Rice Disease Image Datasets** | Community-contributed rice leaf pathology images with disease-level folder labels |
| **Mendeley Data — Rice Leaf Disease Repositories** | Peer-reviewed agricultural image datasets with expert annotations |
| **Academic research datasets** | Published rice pathology datasets from plant disease detection literature (BRRI, IRRI-aligned taxonomies) |
| **Plant pathology image banks** | Supplementary images for under-represented classes (bacterial panicle blight, downy mildew) |

### 4.2 Curation Steps

```
Step 1: SOURCE IDENTIFICATION
    └── Survey 6+ public rice disease image repositories
    └── Map source class names → unified 10-class taxonomy

Step 2: DOWNLOAD & INVENTORY
    └── Collect raw images per source
    └── Log source ID, original resolution, original class label

Step 3: QUALITY FILTERING
    └── Remove corrupted / unreadable files
    └── Remove non-leaf images (background noise, non-rice plants)
    └── Remove exact duplicates (MD5 hash check)
    └── Remove near-duplicates (perceptual hash similarity > 95%)

Step 4: CLASS HARMONISATION
    └── Merge synonym labels (e.g. "Leaf Blast" → blast, "Healthy" → normal)
    └── Assign each image to exactly one of 10 target classes
    └── Balance classes by downsampling majority / augmenting minority

Step 5: STANDARDISATION
    └── Resize all images to 480 × 640 px (bicubic interpolation)
    └── Convert to RGB (drop alpha channel if present)
    └── Save as JPEG quality 95

Step 6: SPLIT & EXPORT
    └── Stratified 70/15/15 train/validation/test split
    └── Verify no leakage between splits (duplicate check across splits)
    └── Export folder structure: data/{train,val,test}/{class_name}/
```

### 4.3 Annotation Protocol

| Rule | Detail |
|------|--------|
| **Label authority** | Source datasets with expert/agronomist annotations retained as-is |
| **Conflict resolution** | Ambiguous images reviewed against IRRI Rice Knowledge Bank symptom guides |
| **Single-label policy** | One primary disease class per image; co-infection images assigned to dominant symptom class |
| **Healthy class criteria** | No visible lesions, spots, streaks, or pest damage on leaf surface |

### 4.4 Data Split Statistics

| Split | Images | Percentage |
|-------|--------|------------|
| Training | 7,994 | 70% |
| Validation | 1,713 | 15% |
| Test | 1,713 | 15% |
| **Total** | **11,420** | 100% |

Each split maintains proportional class representation via stratified sampling.

---

## 5. Preprocessing for Model Training

| Operation | Training | Validation / Test |
|-----------|----------|-------------------|
| Resize | 380×380 (EfficientNet-B4) or architecture-specific | Same |
| Normalisation | ImageNet mean/std | ImageNet mean/std |
| Horizontal flip | Random (p=0.5) | No |
| Vertical flip | Random (p=0.5) | No |
| Rotation | ±15° to ±20° | No |
| Random crop | To input size | Center crop |
| ColorJitter | Brightness, contrast, saturation | No |
| Gaussian blur | Mild (p=0.1) | No |

---

## 6. IoT Sensor Data (Complementary Dataset)

In addition to image data, the project collects **real-time soil and environmental telemetry** via an ESP32 field node:

| Channel | Unit | Source Sensor | Sampling Rate |
|---------|------|---------------|---------------|
| Nitrogen (N) | mg/kg | RS485 NPK probe (Modbus) | Every 5 seconds |
| Phosphorus (P) | mg/kg | RS485 NPK probe (Modbus) | Every 5 seconds |
| Potassium (K) | mg/kg | RS485 NPK probe (Modbus) | Every 5 seconds |
| Soil moisture | % | Capacitive probe (ADC) | Every 5 seconds |
| Soil pH | pH scale | Analog pH sensor (ADC) | Every 5 seconds |
| Temperature | °C | DHT22 | Every 5 seconds |
| Humidity | % RH | DHT22 | Every 5 seconds |

Sensor readings are stored in a SQLite `sensor_readings` table via the Flask `/api/ingest` endpoint and used for nutrient advisory alongside disease predictions.

---

## 7. Dataset Directory Structure

```
data/
├── train/
│   ├── bacterial_leaf_blight/
│   ├── bacterial_leaf_streak/
│   ├── bacterial_panicle_blight/
│   ├── blast/
│   ├── brown_spot/
│   ├── dead_heart/
│   ├── downy_mildew/
│   ├── hispa/
│   ├── normal/
│   └── tungro/
├── val/
│   └── (same 10 class folders)
└── test/
    └── (same 10 class folders)
```

> **Note:** Raw image data is not bundled in this repository due to size (~2–4 GB). The trained model weights (`best_efficientnet_b4.pth`) and inference pipeline are included. Contact the researcher for dataset access requests.

---

## 8. Ethical & Usage Notes

- All source images originate from **publicly available research and community datasets** used for academic research purposes.
- No personally identifiable farmer data is included in the image dataset.
- Sensor data collected via the IoT node is stored locally in the deployment instance (SQLite) and is not shared externally.
- This dataset is intended for **academic research, precision agriculture prototyping, and educational use** under NMIMS University.

---

## 9. Citation

If you use this dataset curation or model pipeline in your research, please cite:

```
Phadale, G. (2025). Precision Agriculture: Rice Disease Detection & Soil Health Monitoring.
NMIMS University, Mumbai. Supervised by Dr. Soni Sweta, MPSTME.
https://github.com/gauravgoodreads/precision-agri-ml-iot
```

---

## 10. Contact

**Gaurav Phadale** — MPSTME, NMIMS University, Mumbai  
**Faculty Mentor:** Dr. Soni Sweta
