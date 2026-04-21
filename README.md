# Hybrid Autonomous-Manual Hospital Logistics Robot

## Overview
This project presents a Hybrid Autonomous-Manual Control Framework for hospital logistics robots. The system combines autonomous navigation with manual human control for efficient medical delivery.

Based on IEEE BECITHCON 2025 research.

## Features
- Autonomous line-following navigation
- Obstacle detection and avoidance
- Bluetooth manual control (button, voice, gesture)
- Hybrid mode switching
- Low-cost implementation

## Flowchart
```mermaid
flowchart TD
    A([Start]) --> B[Initialize System]
    B --> C{Obstacle Detected?}

    C -- Yes --> D[Stop Robot]
    D --> E[Wait Until Cleared]
    E --> B

    C -- No --> F{Manual Command?}
    F -- Yes --> G[Manual Mode]
    G --> H[Execute Command]

    F -- No --> I[Autonomous Mode]
    I --> J[Line Following]

    H --> B
    J --> B
```

## Hardware

| Component | Purpose |
|----------|--------|
| Arduino Uno | Controller |
| IR Sensors | Line detection |
| Ultrasonic Sensor | Obstacle detection |
| HC-05 | Bluetooth |
| L293D | Motor driver |
| DC Motors | Movement |

## Performance

- Navigation Accuracy: 97%
- Obstacle Detection: 100%
- Manual Control: 94%
- Battery Life: ~62 mins

## Future Work
- Computer vision
- LiDAR integration
- Multi-robot systems
