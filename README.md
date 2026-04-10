# Real-time WiFi Attack Detection on Edge AI (NodeMCU)

A hybrid deep learning system that detects Wi-Fi deauthentication attacks in real-time on a NodeMCU (ESP8266) edge device — achieving **96% accuracy** with minimal hardware.

![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat&logo=python&logoColor=white)
![NodeMCU](https://img.shields.io/badge/NodeMCU-ESP8266-E7352C?style=flat)
![Accuracy](https://img.shields.io/badge/Accuracy-96%25-brightgreen?style=flat)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)

> **Published Research — Scientific Reports (Nature Portfolio), 2025**  
> 5,900+ reads since publication  
> [Read the full paper](https://www.nature.com/articles/YOUR_DOI_HERE) <!-- Replace with your actual DOI -->

---

## Overview

Traditional Wi-Fi attack detection requires cloud infrastructure or high-spec servers. This project pushes the detection directly to the **edge** — running a hybrid LSTM/GRU/RNN model on a $3 NodeMCU microcontroller with real-time classification.

**Key contribution:** Achieving production-grade accuracy (96%) on a severely resource-constrained device while maintaining real-time latency.

---

## Results

| Model | Accuracy | Notes |
|-------|----------|-------|
| **Hybrid LSTM/GRU/RNN** | **96%** | Deployed on NodeMCU |
| LSTM only | 91% | Baseline |
| GRU only | 89% | Baseline |

Detection target: **802.11 deauthentication (deauth) attacks**

---

## Architecture

```
wifi-attack-detection-edge-ai/
├── notebooks/
│   ├── 01_data_exploration.ipynb     # Dataset analysis & visualization
│   ├── 02_model_training.ipynb       # LSTM/GRU/RNN training pipeline
│   └── 03_results_analysis.ipynb     # Accuracy, confusion matrix, ROC curves
├── src/
│   ├── data/
│   │   ├── preprocess.py             # Feature extraction from WiFi packets
│   │   └── dataset.py                # Dataset loader
│   ├── models/
│   │   ├── lstm_model.py             # LSTM architecture
│   │   ├── gru_model.py              # GRU architecture
│   │   └── hybrid_model.py           # Hybrid LSTM+GRU+RNN model
│   └── evaluate.py                   # Metrics: accuracy, F1, confusion matrix
├── edge/
│   └── nodemcu_inference.ino         # Arduino sketch for NodeMCU deployment
├── data/
│   └── wifi_traffic_samples/         # Packet capture samples (pcap/csv)
├── outputs/
│   ├── models/                       # Saved .h5 / TFLite models
│   └── figures/                      # Result plots and confusion matrices
├── requirements.txt
└── README.md
```

---

## How It Works

### 1. Data Collection
WiFi packet captures (pcap) are labeled as normal traffic or deauthentication attacks.

### 2. Feature Extraction
Key features extracted per packet:
- Frame type and subtype
- Source / destination MAC
- Signal strength (RSSI)
- Packet inter-arrival time
- Sequence number anomalies

### 3. Model Training
A hybrid deep learning architecture combining LSTM, GRU, and RNN layers captures temporal patterns in the traffic sequence.

```python
model = Sequential([
    LSTM(64, return_sequences=True, input_shape=(SEQ_LEN, N_FEATURES)),
    GRU(32, return_sequences=True),
    SimpleRNN(16),
    Dense(1, activation='sigmoid')
])
```

### 4. Edge Deployment
The trained model is converted to TensorFlow Lite and deployed on NodeMCU for real-time inference at the access point level.

---

## Installation & Usage

```bash
git clone https://github.com/mostafaahmedaly2003/wifi-attack-detection-edge-ai.git
cd wifi-attack-detection-edge-ai
pip install -r requirements.txt

# Run training pipeline
python src/train.py

# Evaluate model
python src/evaluate.py --model outputs/models/hybrid_model.h5

# Launch Jupyter notebooks
jupyter notebook notebooks/
```

---

## Tech Stack

- **Python 3.8+** — training pipeline
- **TensorFlow 2.x** — LSTM/GRU/RNN models
- **TensorFlow Lite** — edge deployment
- **Scapy** — packet parsing
- **Arduino / C++** — NodeMCU sketch
- **pandas, NumPy** — data processing
- **matplotlib, seaborn** — visualization

---

## Research Citation

If you use this work, please cite:

```bibtex
@article{ahmed2025wifi,
  title={Real-time Detection of Wi-Fi Attacks using Hybrid Deep Learning on NodeMCU},
  author={Ahmed, Mostafa},
  journal={Scientific Reports},
  year={2025},
  publisher={Nature Portfolio}
}
```
<!-- Update this citation with the full details from your published paper -->

---

## Related Projects

- [RSSI Indoor Localization](https://github.com/mostafaahmedaly2003/rssi-indoor-localization) — WiFi signal analysis for indoor positioning
- [SOC Monitoring Lab](https://github.com/mostafaahmedaly2003/SOC-monitoring-lab) — Full SOC with Wazuh + Snort + SOAR

---

## Author

**Mostafa Ahmed** — AI/ML Engineer & Researcher  
Teaching Assistant @ Misr University of Science & Technology (MUST)  
[LinkedIn](https://www.linkedin.com/in/mostafa-ahmed-ai/) · [GitHub](https://github.com/mostafaahmedaly2003)
