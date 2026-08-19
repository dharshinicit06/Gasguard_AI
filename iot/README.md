# GasGuard AI — IoT Layer

## Overview

The IoT layer provides the physical and simulated sensor infrastructure for GasGuard AI. It connects gas detection sensors, temperature sensors, and humidity sensors to the cloud platform via ESP32 microcontrollers and MQTT communication.

---

## Hardware Components

| Component | Purpose | Specifications |
|---|---|---|
| **ESP32 Microcontroller** | IoT gateway connecting sensors to the cloud | Wi-Fi, dual-core, low power, multi-channel ADC |
| **Gas Sensor (MQ-2/MQ-5)** | Detects LPG, methane, hydrogen, and other combustible gases | Analog/digital output, 200–10,000 ppm range |
| **Temperature Sensor** | Environmental context for risk assessment | DS18B20 or DHT22, ±0.5°C accuracy |
| **Humidity Sensor** | Environmental context for gas dispersion modeling | DHT22, 0–100% RH range |

---

## Communication Protocol

### MQTT Topics Structure

```
gasguard/{building_id}/{zone_id}/{sensor_id}/reading
gasguard/{building_id}/{zone_id}/{sensor_id}/status
gasguard/{building_id}/{zone_id}/{sensor_id}/health
gasguard/{building_id}/incidents
gasguard/{building_id}/alerts
```

### Message Format

```json
{
  "sensor_id": "sensor_001",
  "building_id": "building_A",
  "zone_id": "zone_1",
  "timestamp": "2024-01-15T10:30:00Z",
  "readings": {
    "gas_ppm": 450,
    "temperature_c": 28.5,
    "humidity_pct": 65.2
  },
  "metadata": {
    "battery_pct": 87,
    "signal_strength_dbm": -45,
    "firmware_version": "1.2.0"
  }
}
```

---

## ESP32 Firmware (Planned)

The ESP32 firmware will:

1. **Read sensors** at configurable intervals (default: 1 second)
2. **Pre-process data** locally (moving average, outlier detection)
3. **Buffer readings** when network is unavailable
4. **Publish via MQTT** to the cloud broker
5. **Run local safety rules** as an offline fallback
6. **Trigger local alarms** (buzzer, LED) when critical thresholds are exceeded
7. **Report health status** periodically

---

## Sensor Simulator

Since physical hardware may not be available during development, a **sensor simulator** is provided to generate realistic sensor data for testing and development.

### Simulator Capabilities

| Feature | Description |
|---|---|
| **Realistic data generation** | Simulates gas concentration, temperature, and humidity readings |
| **Configurable scenarios** | Normal operation, gradual leak, sudden leak, false alarm, sensor malfunction |
| **Multiple buildings** | Simulates sensors across multiple buildings and zones |
| **MQTT output** | Publishes simulated readings to the MQTT broker in the same format as real sensors |
| **Adjustable parameters** | Leak rate, baseline concentrations, environmental noise, sensor drift |

### Simulator Usage (Planned)

```bash
# Start the simulator
python simulator/run.py --config scenarios/gas_leak.json

# Available scenarios
--config scenarios/normal.json          # Normal operation
--config scenarios/gas_leak.json        # Simulated gas leak
--config scenarios/false_alarm.json     # False alarm scenario
--config scenarios/sensor_failure.json  # Sensor malfunction
--config scenarios/multi_building.json  # Multi-building scenario
```

---

## Project Structure (Planned)

```
iot/
├── README.md
├── simulator/
│   ├── README.md
│   ├── run.py
│   ├── config/
│   │   └── scenarios/
│   │       ├── normal.json
│   │       ├── gas_leak.json
│   │       ├── false_alarm.json
│   │       ├── sensor_failure.json
│   │       └── multi_building.json
│   ├── generators/
│   │   ├── gas_sensor.py
│   │   ├── temp_sensor.py
│   │   └── humidity_sensor.py
│   └── utils/
│       ├── mqtt_client.py
│       └── data_formatter.py
├── firmware/
│   ├── README.md
│   ├── esp32/
│   │   ├── main.cpp
│   │   ├── sensors.cpp
│   │   ├── mqtt_handler.cpp
│   │   └── config.h
│   └── platformio.ini
└── docs/
    └── wiring_diagram.md
```

---

## Status

> **Status: Planned — Not yet implemented**
>
> This directory contains the planning documentation for the IoT layer. The sensor simulator will be built in Phase 4 of the development plan. ESP32 firmware is planned for future deployment.

---

## Development Without Hardware

> **The sensor simulator enables full development and testing without physical sensors.**

During development, the simulator generates realistic sensor data that flows through the same MQTT pipeline as real hardware. This allows:
- Backend development and testing
- AI model training and validation
- Frontend integration testing
- End-to-end scenario simulation

---

## Safety Notes

> ⚠️ **Physical sensor deployment must follow local safety regulations and standards.**

- Gas sensors must be properly calibrated before deployment
- Sensor placement must follow manufacturer guidelines
- Regular maintenance and calibration checks are required
- ESP32 local safety rules operate independently of cloud connectivity
