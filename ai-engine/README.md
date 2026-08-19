# GasGuard AI — AI Engine

## Overview

The GasGuard AI engine is the intelligence core of the platform. It processes real-time sensor data to detect anomalies, filter false alarms, calculate risk scores, predict risk zones, and provide explainable AI analysis for every assessment.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| **Python** | Primary programming language |
| **FastAPI** | High-performance async API framework |
| **Scikit-learn** | Machine learning algorithms |
| **SHAP** | Explainable AI (model interpretability) |
| **NumPy / Pandas** | Data processing and analysis |

---

## Planned AI Capabilities

### 🔍 Sensor Anomaly Detection
- Identifies unusual patterns in sensor readings that deviate from normal behavior
- Algorithms: Isolation Forest, Local Outlier Factor, Statistical Process Control
- Continuous learning from new data to improve detection accuracy

### 🚫 False-Alarm Detection
- Distinguishes genuine gas-leak signals from sensor noise, environmental interference, and equipment malfunction
- Multi-sensor correlation: cross-references gas, temperature, and humidity readings
- Pattern analysis: identifies temporal patterns characteristic of false alarms
- Confidence scoring: assigns confidence level to each detection

### 📊 Risk Scoring
- Calculates a **Gas Hazard Risk Score (0–100)** for each detected incident
- Factors considered:
  - Gas concentration level
  - Rate of concentration increase
  - Sensor proximity to occupied areas
  - Environmental conditions (temperature, humidity, ventilation)
  - Building layout and occupancy
  - Historical incident patterns
- Score categories:
  - 0–20: Low (monitoring)
  - 21–50: Moderate (heightened awareness)
  - 51–75: High (prepare for evacuation)
  - 76–100: Critical (immediate evacuation)

### 🏥 Sensor Health Analysis
- Monitors sensor performance metrics over time
- Detects sensor degradation, calibration drift, and impending failures
- Generates maintenance recommendations
- Alerts for sensors requiring immediate attention

### 📈 Trend Analysis
- Identifies long-term patterns in sensor data
- Tracks environmental conditions over time
- Supports predictive maintenance and infrastructure planning
- Generates periodic trend reports

### 🔮 Risk-Zone Prediction
- Projects potential affected zones based on current readings and environmental data
- Uses historical incident patterns and sensor network topology
- Provides probability estimates for zone-level risk
- Updates predictions in real time as conditions change

### 💡 Explainable Risk Analysis
- Provides human-readable explanations for every AI assessment
- Shows which factors contributed most to the risk score
- Builds trust by making AI decisions transparent
- Enables informed decision-making by users and responders

---

## Project Structure (Planned)

```
ai-engine/
├── README.md
├── requirements.txt
├── pyproject.toml
├── .env.example
├── app/
│   ├── main.py              # FastAPI application entry point
│   ├── config.py            # Configuration management
│   ├── api/
│   │   ├── routes/
│   │   │   ├── anomaly.py
│   │   │   ├── risk.py
│   │   │   ├── prediction.py
│   │   │   └── health.py
│   │   └── dependencies.py
│   ├── models/
│   │   ├── anomaly_detector.py
│   │   ├── risk_scorer.py
│   │   ├── false_alarm_filter.py
│   │   ├── zone_predictor.py
│   │   ├── sensor_health.py
│   │   └── explainability.py
│   ├── services/
│   │   ├── data_processor.py
│   │   ├── inference.py
│   │   └── training.py
│   ├── data/
│   │   ├── raw/
│   │   ├── processed/
│   │   └── models/          # Saved trained models
│   ├── utils/
│   └── tests/
├── notebooks/               # Jupyter notebooks for exploration
└── docker/
    └── Dockerfile
```

---

## Model Pipeline

```mermaid
flowchart LR
    A["Raw Sensor Data"] --> B["Preprocessing"]
    B --> C["Feature Extraction"]
    C --> D{"Anomaly Detector"}
    D -->|Normal| E["Continue Monitoring"]
    D -->|Anomaly| F["False-Alarm Filter"]
    F -->|False Alarm| E
    F -->|Genuine| G["Risk Scoring"]
    G --> H["Risk-Zone Prediction"]
    G --> I["Explainability Analysis"]
    H --> J["Incident Management"]
    I --> J
```

---

## Status

> **Status: Planned — Not yet implemented**
>
> This directory contains the planning documentation for the AI engine. Implementation will begin in Phase 5 of the development plan.

---

## Getting Started (When Implemented)

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Start the API server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

---

## AI Safety Principles

> ⚠️ **The AI engine ASSISTS with detection, prediction, and assessment. It does NOT independently control safety-critical physical systems.**

- All AI outputs are recommendations, not commands
- Safety-critical actions use deterministic rule engines
- Human-in-the-loop validation for high-risk decisions
- All AI decisions are logged and auditable
- Explainable AI ensures transparency
