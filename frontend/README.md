# GasGuard AI — Frontend

## Overview

The GasGuard AI frontend is a responsive web application providing real-time gas hazard monitoring, evacuation guidance, and emergency coordination interfaces for residents, building managers, and emergency responders.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| **React** | UI component framework |
| **Vite** | Build tool and development server |
| **Tailwind CSS** | Utility-first CSS for rapid UI development |
| **Leaflet** | Interactive map rendering and hazard visualization |
| **OpenStreetMap** | Map tile provider (free, open-source) |

---

## Planned Screens

### 🏠 Landing Page
- Project introduction and key features overview
- Call-to-action for getting started
- System status overview

### 👤 Resident Dashboard
- Personal risk status and alerts
- Building hazard overview
- Quick access to evacuation routes
- Notification preferences

### 🗺️ Live Hazard Map
- Real-time gas concentration heatmap overlay
- Sensor locations and status indicators
- Risk-zone visualization
- Zoom and pan for building-level detail

### 📋 Incident Details
- Current incident status and severity
- Affected zones and households
- Timeline of events
- Recommended actions

### 🏃 Evacuation Route
- Dynamic, hazard-aware evacuation paths
- Step-by-step evacuation guidance
- Estimated evacuation time
- Alternate route options

### 🎛️ Command Center
- Full operational view for building managers
- Real-time sensor network status
- Incident management controls
- Communication hub for security teams

### 🚒 Responder Dashboard
- Incident summary for emergency services
- Building layout and sensor data
- People-at-risk identification
- Coordination tools

### 🔧 Sensor Health
- Real-time sensor status (online/offline/maintenance)
- Battery levels and calibration status
- Sensor performance history
- Maintenance scheduling

### 📊 Incident History
- Past incidents list with filtering
- Post-incident reports and analytics
- Risk trend visualizations
- Lessons learned summary

---

## Project Structure (Planned)

```
frontend/
├── README.md
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── index.html
├── public/
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   ├── index.css
│   ├── components/
│   │   ├── common/          # Shared UI components
│   │   ├── maps/            # Map and heatmap components
│   │   ├── dashboard/       # Dashboard widgets
│   │   └── evacuation/      # Evacuation route components
│   ├── pages/
│   │   ├── Landing.jsx
│   │   ├── ResidentDashboard.jsx
│   │   ├── HazardMap.jsx
│   │   ├── IncidentDetails.jsx
│   │   ├── EvacuationRoute.jsx
│   │   ├── CommandCenter.jsx
│   │   ├── ResponderDashboard.jsx
│   │   ├── SensorHealth.jsx
│   │   └── IncidentHistory.jsx
│   ├── hooks/
│   ├── context/
│   ├── services/
│   ├── utils/
│   └── assets/
└── .env
```

---

## Status

> **Status: Planned — Not yet implemented**
>
> This directory contains the planning documentation for the frontend application. Implementation will begin in Phase 2 of the development plan.

---

## Getting Started (When Implemented)

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

---

## Design Principles

1. **Mobile-first:** Responsive design that works on phones, tablets, and desktops
2. **Accessible:** WCAG-compliant with screen reader support and high contrast
3. **Real-time:** WebSocket-powered live updates without page refreshes
4. **Actionable:** Every screen leads to clear, actionable next steps
5. **Multilingual:** Support for multiple languages from the start
