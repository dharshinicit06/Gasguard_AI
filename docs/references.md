# References

## Overview

GasGuard AI's design and technical approach are informed by research in IoT-based gas detection, LPG safety systems, real-time monitoring, and emergency response coordination. This document lists the key references and resources that guide the project.

---

## Research Papers

### 1. IoT-Based LPG Gas Leakage Detection

**Source:** ScienceDirect  
**URL:** [https://www.sciencedirect.com/science/article/abs/pii/S2214785322070225](https://www.sciencedirect.com/science/article/abs/pii/S2214785322070225)

**Relevance to GasGuard AI:**
This paper explores the design and implementation of IoT-based systems for LPG gas leak detection. It provides foundational knowledge on:
- Sensor selection and calibration for LPG detection
- IoT architecture for real-time gas monitoring
- Alert mechanisms for gas-leak scenarios

**Application in GasGuard AI:** Informs the IoT gateway layer design and sensor integration approach.

---

### 2. LPG Condition Monitoring & Emergency Systems

**Source:** ScienceDirect  
**URL:** [https://www.sciencedirect.com/org/science/article/abs/pii/S1708528421000303](https://www.sciencedirect.com/org/science/article/abs/pii/S1708528421000303)

**Relevance to GasGuard AI:**
This paper addresses condition monitoring systems for LPG storage and distribution, with emphasis on emergency response integration. Key topics include:
- Continuous monitoring approaches for LPG infrastructure
- Integration of monitoring systems with emergency protocols
- Risk assessment methodologies for gas storage facilities

**Application in GasGuard AI:** Informs the risk scoring methodology and emergency coordination protocols.

---

### 3. LPG Gas Leakage & Accident Prevention

**Source:** IEEE Xplore  
**URL:** [https://ieeexplore.ieee.org/document/10465378/](https://ieeexplore.ieee.org/document/10465378/)

**Relevance to GasGuard AI:**
This IEEE paper focuses on gas leak detection systems and accident prevention strategies. Key contributions include:
- Multi-sensor approaches for gas leak detection
- False-alarm reduction techniques
- Prevention strategies based on early detection

**Application in GasGuard AI:** Directly informs the AI false-alarm detection module and multi-sensor validation approach.

---

### 4. Enhancing Gas Leak Detection with IoT

**Source:** ScienceDirect  
**URL:** [https://www.sciencedirect.com/science/article/pii/S1877050924007671](https://www.sciencedirect.com/science/article/pii/S1877050924007671)

**Relevance to GasGuard AI:**
This paper explores how IoT technologies enhance gas leak detection capabilities. Topics include:
- IoT sensor network architectures for gas monitoring
- Data processing pipelines for real-time sensor data
- Integration of IoT with cloud-based analytics

**Application in GasGuard AI:** Informs the MQTT-based data pipeline and cloud integration architecture.

---

## Technical Specifications

### 5. MQTT Specification

**Source:** MQTT.org  
**URL:** [https://mqtt.org/mqtt-specification/](https://mqtt.org/mqtt-specification/)

**Relevance to GasGuard AI:**
MQTT is the primary communication protocol between IoT sensors and the cloud backend. The official specification provides:
- Protocol architecture and message format
- Quality of Service (QoS) levels for reliable delivery
- Topic naming conventions for scalable deployments
- Security considerations (TLS, authentication)

**Application in GasGuard AI:** Defines the real-time data transport layer between ESP32 gateways and the backend.

---

### 6. OpenStreetMap

**Source:** OpenStreetMap  
**URL:** [https://www.openstreetmap.org/](https://www.openstreetmap.org/)

**Relevance to GasGuard AI:**
OpenStreetMap (OSM) provides the mapping foundation for GasGuard AI's hazard visualization and evacuation routing. Benefits include:
- Free, open-source map data with global coverage
- Customizable map tiles for indoor/building overlays
- Rich geographic data for route calculation
- Active community maintaining up-to-date data

**Application in GasGuard AI:** Powers the Leaflet-based hazard heatmap and dynamic evacuation routing visualization.

---

## Additional Resources

### Sensors & Hardware

| Resource | Description |
|---|---|
| [ESP32 Documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/) | Official ESP32 development framework documentation |
| [MQ-2 Gas Sensor Datasheet](http://www.waveshare.com/MQ-2-Gas-Sensor.htm) | Technical specifications for common LPG/methane sensor |
| [MQTT for ESP32](https://github.com/256dpi/arduino-mqtt) | Arduino MQTT library for ESP32 development |

### AI & Machine Learning

| Resource | Description |
|---|---|
| [Scikit-learn Documentation](https://scikit-learn.org/stable/) | Machine learning library documentation |
| [SHAP (Explainable AI)](https://shap.readthedocs.io/) | Framework for explaining ML model predictions |
| [Isolation Forest for Anomaly Detection](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.IsolationForest.html) | Algorithm used for sensor anomaly detection |

### Frontend & Mapping

| Resource | Description |
|---|---|
| [Leaflet.js Documentation](https://leafletjs.com/reference.html) | Interactive map library for hazard visualization |
| [React Documentation](https://react.dev/) | Frontend framework documentation |
| [Tailwind CSS Documentation](https://tailwindcss.com/docs) | Utility-first CSS framework |

### Backend & Infrastructure

| Resource | Description |
|---|---|
| [Node.js Documentation](https://nodejs.org/docs/) | Server-side JavaScript runtime |
| [Express.js Documentation](https://expressjs.com/) | Web framework for Node.js |
| [FastAPI Documentation](https://fastapi.tiangolo.com/) | Modern Python API framework |
| [PostgreSQL Documentation](https://www.postgresql.org/docs/) | Relational database documentation |

---

## Citation Format

If you reference GasGuard AI in academic or professional contexts, please cite:

```
GasGuard AI: AI-Powered Real-Time Gas Hazard Detection, Risk Prediction
and Emergency Coordination Platform. 2024.
```

---

> **GasGuard AI builds upon established research in IoT-based gas detection, real-time monitoring, and intelligent emergency response systems.**
