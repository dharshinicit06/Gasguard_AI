# GasGuard AI — Backend

## Overview

The GasGuard AI backend provides the server-side infrastructure for real-time data processing, API services, authentication, incident management, and notification delivery. It serves as the central hub connecting IoT sensors, AI engine, and frontend applications.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| **Node.js** | Server-side JavaScript runtime |
| **Express** | Web framework for REST APIs |
| **WebSockets** | Real-time bidirectional communication |
| **MQTT Client** | IoT sensor data ingestion |
| **JWT** | Authentication and authorization |
| **PostgreSQL** | Primary relational database |

---

## Planned Capabilities

### 🔌 REST APIs

| API Category | Description |
|---|---|
| **Auth APIs** | User registration, login, token refresh, role management |
| **Building APIs** | CRUD for buildings, zones, and floor plans |
| **Sensor APIs** | Sensor registration, status, health data |
| **Incident APIs** | Incident CRUD, timeline, status management |
| **Risk APIs** | Risk scores, heatmaps, prediction data |
| **Evacuation APIs** | Route generation, status updates |
| **Notification APIs** | Alert distribution, delivery status |
| **Analytics APIs** | Historical data, trends, reports |

### 🔄 WebSocket Server

- Real-time sensor data streaming to connected clients
- Instant incident notifications
- Live dashboard updates
- Evacuation route push updates

### 📡 MQTT Integration

- Subscribe to sensor data topics (per building/zone/sensor)
- Ingest and validate incoming sensor readings
- Forward validated data to AI engine
- Publish configuration and commands back to IoT devices

### 🔐 Authentication & Authorization

- JWT-based authentication
- Role-based access control (RBAC)
- Roles: Resident, Building Manager, Security, Responder, Admin
- API key management for IoT devices

### 🚨 Incident Management

- Incident lifecycle: Detected → Verified → Active → Escalated → Resolved
- Automated incident creation from AI risk engine triggers
- Manual incident creation by authorized users
- Timeline tracking for all incident events
- Post-incident report generation

### 📬 Notification Services

| Channel | Implementation |
|---|---|
| **Push Notifications** | Firebase Cloud Messaging (FCM) |
| **SMS** | Twilio / Vonage integration |
| **Email** | Nodemailer / SendGrid |
| **Voice Alerts** | Web Speech API (frontend-side) |

---

## Project Structure (Planned)

```
backend/
├── README.md
├── package.json
├── .env.example
├── src/
│   ├── index.js
│   ├── app.js
│   ├── config/
│   │   ├── database.js
│   │   ├── mqtt.js
│   │   └── websocket.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── buildings.js
│   │   ├── sensors.js
│   │   ├── incidents.js
│   │   ├── risk.js
│   │   ├── evacuation.js
│   │   ├── notifications.js
│   │   └── analytics.js
│   ├── middleware/
│   │   ├── auth.js
│   │   ├── rbac.js
│   │   └── validation.js
│   ├── models/
│   ├── services/
│   │   ├── mqttService.js
│   │   ├── incidentService.js
│   │   ├── notificationService.js
│   │   └── aiIntegration.js
│   ├── utils/
│   └── websocket/
│       └── handler.js
├── tests/
└── migrations/
```

---

## Status

> **Status: Planned — Not yet implemented**
>
> This directory contains the planning documentation for the backend application. Implementation will begin in Phase 3 of the development plan.

---

## Getting Started (When Implemented)

```bash
# Install dependencies
npm install

# Set up environment variables
cp .env.example .env

# Run database migrations
npm run migrate

# Start development server
npm run dev
```

---

## API Design Principles

1. **RESTful:** Standard HTTP methods and status codes
2. **Versioned:** API versioning for backward compatibility
3. **Documented:** OpenAPI/Swagger documentation
4. **Secure:** Authentication required for all endpoints (except health checks)
5. **Real-time:** WebSocket for push updates, REST for request-response
