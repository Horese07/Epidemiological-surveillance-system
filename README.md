# 🦠 Système de Surveillance Épidémiologique IoT, Reseau , Cloud AWS et Big Data

**Real-time contact tracing platform for large-scale events using IoT, machine learning, and cloud computing**

---

## 📋 Overview

This project implements a complete end-to-end epidemiological surveillance system designed to monitor disease transmission risk in large gatherings (sporting events, festivals, universities). The platform processes real-time proximity data from 50+ ESP32-based IoT wearables, predicts contact distances using machine learning, and delivers actionable risk analytics through interactive dashboards.

**Key Achievement**: Built a production-ready Big Data architecture on Azure Cloud achieving **0.45m mean absolute error** in distance prediction and **<10 minute end-to-end latency** from contact detection to risk alerting.

---

## 🏗️ Architecture
IoT Layer → Streaming → Processing → Storage → Visualization
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ESP32 Bracelets → Azure Event Hubs → Spark/Databricks → Delta Lake → Power BI
(ESP-NOW)      (Kafka-Compatible)  (ML Prediction)      (Parquet)      (Real-time Dashboards)
Copy

### Core Components
- **Edge Devices**: Custom ESP32 bracelets with BLE proximity sensing
- **Ingestion**: Azure Event Hubs streaming 500+ messages/minute
- **Processing**: Apache Spark jobs for deduplication, ML inference, and risk scoring
- **Storage**: Delta Lake for optimized, versioned data storage
- **Analytics**: Power BI dashboards with automated 10-minute refresh

---

## 🧠 Machine Learning

### Distance Prediction Model
- **Algorithm**: Random Forest Regressor
- **Features**: RSSI signal strength, environmental noise
- **Target**: True distance (0.5m - 10m range)
- **Performance**: MAE = 0.45m, R² = 0.89, Inference <5ms

### Data Sources
- **NetLogo 3D Simulation**: 500K+ synthetic contact events with ground-truth distances
- **BLE RSSI Dataset**: 1,420+ real-world indoor localization samples (Waldo Library)
- **Environmental Sensors**: CO₂, temperature, humidity for context

---

## 🛠️ Technologies

| Category | Stack |
|----------|-------|
| **IoT** | ESP32, ESP-NOW Protocol, BLE |
| **Cloud** | Azure Event Hubs, Databricks, Blob Storage |
| **Big Data** | Apache Spark 3.x, Delta Lake, Kafka |
| **ML** | scikit-learn, MLflow, Random Forest |
| **Visualization** | Power BI, matplotlib |
| **Simulation** | NetLogo 3D |
| **Languages** | Python 3.9+, SQL |

---

## 📊 Key Metrics

- **Throughput**: 730+ messages/batch processed
- **Compression**: 80% data reduction via intelligent deduplication
- **Scalability**: Architecture supports 1000+ concurrent devices
- **Latency**: <10 minutes from contact to dashboard
- **Risk Categories**: High (80), Medium (220), Low (700) contacts analyzed

---

## 📁 Repository Structure
├── src/
│   ├── iot/               # ESP32 firmware (Arduino/C++)
│   ├── simulation/        # NetLogo 3D models
│   ├── pipeline/          # Spark ETL jobs
│   ├── ml/               # Random Forest training & inference
│   └── dashboard/         # Power BI templates
├── data/
│   ├── raw/              # NetLogo simulation output
│   └── processed/        # ML-ready datasets
├── notebooks/
│   ├── eda.ipynb         # Exploratory analysis
│   └── ml_training.ipynb # Model development
└── docs/
└── architecture.png   # System diagram
Copy

---

## 🚀 Getting Started

### Prerequisites
- Azure subscription (Event Hubs, Databricks)
- Python 3.9+
- ESP32 development environment

### Installation
```bash
# Clone repository
git clone https://github.com/yourusername/epidemiological-surveillance.git
cd epidemiological-surveillance

# Install Python dependencies
pip install -r requirements.txt

# Configure Azure credentials
cp config/azure_template.json config/azure.json
# Edit azure.json with your credentials
Run Simulation
bash
Copy
# Start NetLogo 3D simulation
netlogo simulation/contact_tracing.nlogo
Deploy Pipeline
bash
Copy
# Submit Spark job to Databricks
databricks jobs create --json-file pipeline/surveillance_job.json
📈 Results
Model Comparison
Table
Copy
Method	Mean Error	Relative Performance
Classical Trilateration	10.0m	Baseline
Random Forest (Ours)	0.45m	22x improvement
Dashboard Insights
Contact Network Graph: Real-time visualization of risk clusters
Proximity Heatmap: Spatial density of high-risk interactions
Alert System: Automated notifications for exposed individuals
🔮 Future Roadmap
Phase 2: Deep Learning model for pathogen-specific risk assessment
Mobile App: React Native application for user alerts and QR scanning
Edge ML: On-device model inference for privacy-preserving processing
Agricultural Adaptation: Core architecture transferable to precision agriculture (soil sensors, satellite data)
👥 Team
ELACHGUAR Elhoucine - Data Science & Big Data Architecture
Chaymae Belfaik - IoT Development & Simulation
Asmae Mesbah - Machine Learning & Visualization
Dr. Ait Lahcen - Academic Supervision
📄 License
This project is developed as part of an academic final-year thesis. Please contact the team for collaboration inquiries.
🔗 Links
Project Presentation (HTML)
Dataset Documentation
Architecture Deep Dive
Copy

---

**To use**: Copy this markdown into your `README.md` file. Replace placeholder links (`https://github.com/yourusername/...`) with your actual repository URL. The badges in the Technologies table use emoji for clean rendering on GitHub.
