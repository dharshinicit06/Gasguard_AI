# GasGuard AI — Database

## Overview

GasGuard AI uses PostgreSQL as the primary relational database for structured data storage. The database schema supports users, buildings, sensors, incidents, risk scores, evacuations, notifications, and analytics.

---

## Technology

| Component | Technology |
|---|---|
| **Database** | PostgreSQL 15+ |
| **ORM** | Prisma / Sequelize (planned) |
| **Migrations** | Prisma Migrate / Knex.js |
| **Real-time Sync** | Firebase Realtime DB (supplementary) |

---

## Planned Entities

### 👤 Users

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| email | VARCHAR | Unique email address |
| name | VARCHAR | Full name |
| role | ENUM | resident, manager, security, responder, admin |
| building_id | UUID | Associated building (FK) |
| phone | VARCHAR | Phone number for SMS alerts |
| language | VARCHAR | Preferred language for alerts |
| created_at | TIMESTAMP | Account creation date |
| updated_at | TIMESTAMP | Last update date |

### 🏢 Buildings

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| name | VARCHAR | Building name |
| address | TEXT | Physical address |
| latitude | DECIMAL | GPS latitude |
| longitude | DECIMAL | GPS longitude |
| floors | INTEGER | Number of floors |
| type | ENUM | residential, commercial, industrial, mixed |
| created_at | TIMESTAMP | Creation date |

### 🗺️ Zones

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| building_id | UUID | Associated building (FK) |
| name | VARCHAR | Zone name (e.g., "Floor 3, Wing A") |
| floor | INTEGER | Floor number |
| area_polygon | JSONB | GeoJSON polygon for zone boundaries |
| risk_level | ENUM | low, moderate, high, critical |

### 📡 Sensors

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| zone_id | UUID | Associated zone (FK) |
| type | ENUM | gas, temperature, humidity, multi |
| model | VARCHAR | Sensor model identifier |
| status | ENUM | online, offline, maintenance, error |
| last_reading_at | TIMESTAMP | Last data received |
| battery_pct | INTEGER | Battery level (if applicable) |
| calibration_date | DATE | Last calibration date |
| installed_at | TIMESTAMP | Installation date |

### 📊 SensorReadings

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| sensor_id | UUID | Associated sensor (FK) |
| gas_ppm | DECIMAL | Gas concentration in PPM |
| temperature_c | DECIMAL | Temperature in Celsius |
| humidity_pct | DECIMAL | Humidity percentage |
| timestamp | TIMESTAMP | Reading timestamp |
| is_anomaly | BOOLEAN | AI-flagged anomaly |
| risk_score | INTEGER | Associated risk score (0–100) |

### 🚨 Incidents

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| building_id | UUID | Associated building (FK) |
| status | ENUM | detected, verified, active, escalated, resolved |
| severity | ENUM | low, moderate, high, critical |
| risk_score | INTEGER | Gas Hazard Risk Score (0–100) |
| gas_type | VARCHAR | Detected gas type |
| detected_at | TIMESTAMP | When the incident was first detected |
| verified_at | TIMESTAMP | When the incident was verified |
| resolved_at | TIMESTAMP | When the incident was resolved |
| affected_zones | JSONB | List of affected zone IDs |
| triggered_by | UUID | Sensor that triggered the incident (FK) |
| created_at | TIMESTAMP | Record creation date |

### 📈 RiskScores

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| incident_id | UUID | Associated incident (FK) |
| score | INTEGER | Risk score (0–100) |
| factors | JSONB | Contributing factors breakdown |
| predicted_zones | JSONB | Predicted risk zones |
| explanation | TEXT | Human-readable AI explanation |
| calculated_at | TIMESTAMP | Calculation timestamp |

### 🏃 Evacuations

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| incident_id | UUID | Associated incident (FK) |
| user_id | UUID | Evacuating user (FK) |
| route | JSONB | Evacuation route coordinates |
| status | ENUM | pending, in_progress, completed, failed |
| started_at | TIMESTAMP | Evacuation start time |
| completed_at | TIMESTAMP | Evacuation completion time |
| estimated_duration_sec | INTEGER | Estimated evacuation time |

### 📬 Notifications

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | Recipient (FK) |
| incident_id | UUID | Associated incident (FK) |
| channel | ENUM | push, sms, email, voice |
| title | VARCHAR | Notification title |
| message | TEXT | Notification content |
| status | ENUM | pending, sent, delivered, failed |
| sent_at | TIMESTAMP | Send timestamp |
| delivered_at | TIMESTAMP | Delivery confirmation timestamp |

### 🚒 Responders

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | Associated user (FK) |
| organization | VARCHAR | Fire department, EMS, etc. |
| specialization | VARCHAR | Area of expertise |
| available | BOOLEAN | Current availability status |
| assigned_incident | UUID | Currently assigned incident (FK) |

### 📋 IncidentReports

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| incident_id | UUID | Associated incident (FK) |
| summary | TEXT | Incident summary |
| timeline | JSONB | Chronological event log |
| lessons_learned | TEXT | Post-incident analysis |
| generated_at | TIMESTAMP | Report generation time |
| generated_by | VARCHAR | auto, user_id |

---

## Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ BUILDINGS : belongs_to
    BUILDINGS ||--o{ ZONES : contains
    ZONES ||--o{ SENSORS : has
    SENSORS ||--o{ SENSOR_READINGS : produces
    BUILDINGS ||--o{ INCIDENTS : has
    INCIDENTS ||--o{ RISK_SCORES : generates
    INCIDENTS ||--o{ EVACUATIONS : triggers
    INCIDENTS ||--o{ NOTIFICATIONS : sends
    INCIDENTS ||--o{ INCIDENT_REPORTS : produces
    USERS ||--o{ EVACUATIONS : performs
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ RESPONDERS : is
    BUILDINGS ||--o{ RESPONDERS : deployed_at
```

---

## Status

> **Status: Planned — Not yet implemented**
>
> This directory contains the planned database schema. Implementation will begin in Phase 3 of the development plan.

---

## Data Retention Policy

| Data Type | Retention Period |
|---|---|
| Sensor readings | 90 days (raw), aggregated indefinitely |
| Incidents | Indefinite |
| Risk scores | Indefinite |
| Notifications | 30 days |
| Incident reports | Indefinite |
| User data | Until account deletion |

---

## Scalability Considerations

- **Partitioning:** SensorReadings table partitioned by time range for query performance
- **Indexing:** Strategic indexes on timestamp, sensor_id, building_id, and status fields
- **Archival:** Historical data moved to archive tables for long-term storage
- **Read replicas:** For analytics queries to avoid impacting production workload
