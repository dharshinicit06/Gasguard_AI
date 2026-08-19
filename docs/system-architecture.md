# System Architecture

## Overview

GasGuard AI is built on a layered architecture designed for real-time data processing, intelligent risk assessment, and coordinated emergency response. The system integrates IoT sensor hardware, AI-powered analytics, and multi-stakeholder dashboards into a unified platform.

---

## High-Level Architecture

```
Existing Gas Sensors
        ↓
ESP32 / IoT Gateway
        ↓
MQTT / Real-Time Data Layer
        ↓
AI Risk Engine + Rule Engine
        ↓
Incident Management Engine
        ↓
Resident App / Command Center / Responder Dashboard
        ↓
Alerts + Evacuation + Incident Tracking
        ↓
Incident Reports + Historical Analytics
```

---

## Architecture Diagram (Mermaid)

```mermaid
flowchart TD
    subgraph HARDWARE["🔧 Hardware Layer"]
        GS1["Gas Sensor 1"]
        GS2["Gas Sensor 2"]
        GS3["Gas Sensor N"]
        TS["Temperature Sensor"]
        HS["Humidity Sensor"]
    end

    subgraph IOT["📡 IoT Gateway Layer"]
        ESP32["ESP32 Microcontroller"]
        LOCAL["Local Processing & Buffering"]
    end

    subgraph DATA["🔄 Real-Time Data Layer"]
        MQTT["MQTT Broker"]
        WS["WebSocket Server"]
        FIREBASE["Firebase Realtime DB"]
    end

    subgraph AI["🧠 AI Risk Engine"]
        ANOMALY["Anomaly Detection"]
        SCORING["Risk Scoring Engine"]
        PREDICT["Risk-Zone Prediction"]
        RULES["Rule Engine"]
        XAI["Explainable AI"]
    end

    subgraph INCIDENT["🚨 Incident Management Engine"]
        IM["Incident Manager"]
        EVAC["Evacuation Router"]
        ALERT["Alert Dispatcher"]
        TIMELINE["Incident Timeline"]
    end

    subgraph PRESENTATION["📱 Presentation Layer"]
        RESIDENT["Resident App"]
        CMD["Command Center"]
        RESPONDER["Responder Dashboard"]
        SENSOR_HEALTH["Sensor Health Monitor"]
    end

    subgraph STORAGE["💾 Storage Layer"]
        PG["PostgreSQL"]
        HISTORICAL["Historical Analytics"]
        REPORTS["Incident Reports"]
    end

    GS1 & GS2 & GS3 & TS & HS --> ESP32
    ESP32 --> LOCAL
    LOCAL --> MQTT
    MQTT --> WS
    MQTT --> FIREBASE

    MQTT --> ANOMALY
    ANOMALY --> SCORING
    SCORING --> PREDICT
    RULES --> SCORING
    SCORING --> XAI

    SCORING --> IM
    PREDICT --> IM
    IM --> EVAC
    IM --> ALERT
    IM --> TIMELINE

    IM --> RESIDENT
    IM --> CMD
    IM --> RESPONDER
    EVAC --> RESIDENT
    ALERT --> RESIDENT
    ALERT --> RESPONDER
    TIMELINE --> CMD

    IM --> PG
    PG --> HISTORICAL
    PG --> REPORTS
```

---

## Layer Descriptions

### 1. 🔧 Hardware Layer

The foundation of GasGuard AI's data collection. This layer includes:

| Component | Purpose |
|---|---|
| **Gas Sensors** | Detect LPG, methane, CO, and other combustible/toxic gases |
| **Temperature Sensor** | Environmental context for risk assessment |
| **Humidity Sensor** | Environmental context for gas dispersion modeling |
| **Existing Detectors** | Leverages already-installed gas detection hardware |

> GasGuard AI is designed to integrate with existing sensor infrastructure, minimizing hardware costs and deployment complexity.

### 2. 📡 IoT Gateway Layer

| Component | Purpose |
|---|---|
| **ESP32 Microcontroller** | Low-cost, Wi-Fi-enabled IoT gateway connecting sensors to the cloud |
| **Local Processing** | Pre-filters and buffers sensor data, reducing network load and enabling offline detection |

The ESP32 provides:
- Multi-sensor analog/digital input support
- Wi-Fi connectivity for cloud communication
- Local processing capability for offline safety logic
- Low power consumption for continuous operation

### 3. 🔄 Real-Time Data Layer

| Component | Purpose |
|---|---|
| **MQTT Broker** | Lightweight pub/sub protocol for real-time sensor data transmission |
| **WebSocket Server** | Bi-directional real-time updates to frontend dashboards |
| **Firebase Realtime DB** | Cloud-based real-time data synchronization and offline support |

MQTT is the primary data transport because:
- Lightweight protocol ideal for IoT devices
- Reliable delivery with QoS levels
- Topic-based pub/sub architecture supports multi-building scaling
- Low bandwidth requirements

### 4. 🧠 AI Risk Engine

The intelligence core of GasGuard AI:

| Component | Purpose |
|---|---|
| **Anomaly Detection** | Identifies unusual sensor patterns that may indicate a gas leak |
| **Risk Scoring Engine** | Calculates a Gas Hazard Risk Score (0–100) based on multiple factors |
| **Risk-Zone Prediction** | Projects potential affected zones using ML models |
| **Rule Engine** | Deterministic safety rules for critical thresholds and fail-safe actions |
| **Explainable AI (XAI)** | Provides human-readable explanations for AI risk assessments |

**Key Design Principles:**
- AI **assists** with detection and prediction; it does not **control** safety-critical systems
- Rule engine operates independently of AI for safety-critical decisions
- All AI outputs include explanations for transparency and trust

### 5. 🚨 Incident Management Engine

| Component | Purpose |
|---|---|
| **Incident Manager** | Lifecycle management of gas-leak incidents (creation, escalation, resolution) |
| **Evacuation Router** | Generates dynamic safe evacuation routes based on real-time hazard data |
| **Alert Dispatcher** | Manages multi-channel alert distribution (push, SMS, email, voice) |
| **Incident Timeline** | Maintains a chronological record of all incident events |

### 6. 📱 Presentation Layer

| Component | Purpose |
|---|---|
| **Resident App** | Mobile/web interface for residents: alerts, hazard map, evacuation routes |
| **Command Center** | Centralized dashboard for building managers and security: full operational view |
| **Responder Dashboard** | Specialized view for emergency responders: incident details, risk data |
| **Sensor Health Monitor** | Real-time monitoring of sensor status, battery, and calibration |

### 7. 💾 Storage Layer

| Component | Purpose |
|---|---|
| **PostgreSQL** | Primary relational database for structured data (users, buildings, sensors, incidents) |
| **Historical Analytics** | Aggregated data for trend analysis and AI model training |
| **Incident Reports** | Generated reports for each incident for review and compliance |

---

## Data Flow

```mermaid
sequenceDiagram
    participant Sensor as Gas Sensor
    participant ESP32 as ESP32 Gateway
    participant MQTT as MQTT Broker
    participant AI as AI Risk Engine
    participant Incident as Incident Manager
    participant App as Resident App
    participant Cmd as Command Center

    Sensor->>ESP32: Gas concentration reading
    ESP32->>MQTT: Publish sensor data (Topic: building/zone/sensor)
    MQTT->>AI: Forward sensor data
    AI->>AI: Anomaly detection + Risk scoring
    AI->>Incident: Risk Score + Predicted zones

    alt Risk Score >= Threshold
        Incident->>App: Emergency alert + Evacuation route
        Incident->>Cmd: Incident notification + Live data
        Incident->>Cmd: Affected zone heatmap
    end

    App->>Cmd: Resident status updates
    Cmd->>Incident: Coordination commands
    Incident->>App: Updated evacuation routes
```

---

## Communication Protocols

| Protocol | Use Case |
|---|---|
| **MQTT** | Sensor-to-cloud data transmission (IoT → Backend) |
| **WebSockets** | Real-time dashboard updates (Backend → Frontend) |
| **REST API** | Standard CRUD operations and configuration |
| **Firebase** | Real-time sync and offline data persistence |

---

## Deployment Architecture

```mermaid
flowchart LR
    subgraph EDGE["Edge / On-Premise"]
        ESP32["ESP32 Sensors"]
        LOCAL_AI["Local Safety Rules"]
    end

    subgraph CLOUD["Cloud Platform"]
        MQTT_C["MQTT Broker"]
        BE["Backend API"]
        AI_S["AI Service"]
        DB["Database"]
        FIREBASE_C["Firebase"]
    end

    subgraph CLIENTS["Client Devices"]
        MOBILE["Mobile App"]
        WEB["Web Dashboard"]
        RESP_D["Responder Dashboard"]
    end

    ESP32 -->|MQTT| MQTT_C
    LOCAL_AI -.->|Offline Safety| ESP32
    MQTT_C --> BE
    MQTT_C --> AI_S
    BE --> DB
    BE --> FIREBASE_C
    BE -->|WebSocket| MOBILE
    BE -->|WebSocket| WEB
    BE -->|WebSocket| RESP_D
```

---

## Scalability Considerations

| Dimension | Approach |
|---|---|
| **Multi-building** | MQTT topic hierarchy supports per-building/per-zone data isolation |
| **High sensor density** | ESP32 local pre-processing reduces cloud load |
| **Concurrent users** | WebSocket connections managed via connection pooling |
| **Data growth** | Time-series partitioning in PostgreSQL for historical data |
| **AI model scaling** | FastAPI service supports horizontal scaling |

---

## Security Considerations

| Concern | Approach |
|---|---|
| Data in transit | TLS encryption for MQTT, HTTPS for APIs |
| Authentication | JWT-based auth with role-based access control |
| Data at rest | Encrypted database storage |
| API security | Rate limiting, input validation, CORS policies |
| IoT security | Device authentication and encrypted communication |

---

> **Architecture designed for reliability, scalability, and safety-first intelligence.**
