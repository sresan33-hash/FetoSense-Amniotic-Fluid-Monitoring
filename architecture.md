# System Architecture – Amniotic Fluid Level Monitoring System

## 1. Overview

The proposed system is an external sensing-based physical model designed for monitoring variations in measurements associated with amniotic fluid levels during pregnancy. It integrates external sensors, data acquisition, signal processing, wireless communication, and a mobile application for real-time monitoring and alert notifications.

## 2. Proposed System Architecture

```mermaid
flowchart TD
    A([START]) --> B[External Sensing Unit]
    B --> C[Data Acquisition]
    C --> D[Microcontroller]
    D --> E[Signal Processing]
    E --> F[Wireless Communication]
    F --> G[Mobile Application]
    G --> H[Display Sensor Readings]
    H --> I{Threshold Crossed?}
    I -->|Yes| J[Generate Alert Notification]
    I -->|No| K[Continue Monitoring]
    J --> K
    K --> B
```

## 3. Functional Components

### A. External Sensing Unit

- Collects physical measurements using external sensors.
- Provides sensor readings for monitoring variations.
- Enables non-invasive external data collection.

### B. Data Acquisition

- Receives signals from the external sensors.
- Converts sensor signals into digital readings.
- Transfers collected data to the processing unit.

### C. Signal Processing

- Processes incoming sensor readings.
- Performs signal filtering and noise reduction.
- Identifies variations in the collected measurements.

### D. Microcontroller

- Receives and processes sensor data.
- Evaluates readings against configured prototype thresholds.
- Controls data transmission to the mobile application.

### E. Wireless Communication

- Transfers processed readings wirelessly.
- Establishes communication between the hardware and mobile application.
- Supports real-time data updates.

### F. Mobile Application

- Displays collected sensor readings.
- Provides monitoring information.
- Presents system status and notifications.

### G. Alert and Notification System

- Identifies readings crossing configured thresholds.
- Generates alert notifications.
- Provides notifications through the mobile application.

## 4. Project Status

This project represents an educational physical-model prototype demonstrating external sensing, data acquisition, signal processing, wireless communication, and mobile application integration.

The prototype is intended for demonstration and research purposes. It does not directly measure amniotic fluid volume or provide a clinically validated diagnosis. Clinical validation against established ultrasound measurements would be required before any medical application.
