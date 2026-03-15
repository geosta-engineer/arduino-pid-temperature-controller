# 🌡️ Arduino PID Temperature Controller

> 🔒 **Source code is private.** This repository is a project showcase only. For inquiries, visit [my portfolio](https://geosta-engineer.github.io/gs-portfolio/) or contact giorgos.stavaras@gmail.com

![Arduino](https://img.shields.io/badge/Arduino-Mega%202560-00979D?style=flat-square&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)
![PID](https://img.shields.io/badge/Algorithm-PID%20Control-orange?style=flat-square)
![MAX31855](https://img.shields.io/badge/Sensor-MAX31855-red?style=flat-square)
![SD Card](https://img.shields.io/badge/Logging-SD%20Card-lightgrey?style=flat-square)

## Overview

A precise closed-loop temperature control system built around an Arduino Mega 2560. A K-type thermocouple reads process temperature via a MAX31855 SPI interface, feeding a software PID controller that drives a PWM-controlled solid-state relay (SSR) for heating element modulation. Real-time temperature curves are plotted on a 128x64 OLED/LCD display, and all readings are logged with timestamps to an SD card for post-process analysis.

## Tech Stack

- **Arduino Mega 2560** — microcontroller with sufficient I/O and SRAM
- **C++17** — firmware with Arduino framework and custom PID library
- **PID algorithm** — proportional-integral-derivative control loop (tunable Kp, Ki, Kd)
- **MAX31855** — SPI thermocouple-to-digital converter (±2°C accuracy)
- **128x64 LCD / OLED** — real-time temperature graph and setpoint display
- **SD card module (SPI)** — CSV data logging with RTC timestamps

## Key Features

- PID-based PWM output for smooth, overshoot-free heating control
- Thermocouple reading via MAX31855 with cold-junction compensation
- Real-time temperature graph plotted on LCD (scrolling time window)
- SD card data logging: timestamp, setpoint, actual temp, PID output (CSV)
- Serial command interface for live Kp/Ki/Kd tuning without reflashing
- Configurable setpoint ramp rate to prevent thermal shock

## Architecture

```
    K-Type Thermocouple
           │ analog mV
           ▼
    ┌─────────────┐
    │  MAX31855   │──SPI──┐
    │ (TC-to-dig) │       │
    └─────────────┘       │
                          ▼
              ┌─────────────────────┐
              │   Arduino Mega 2560 │
              │                     │
              │  ┌───────────────┐  │
              │  │  PID Controller│  │
              │  │  Kp | Ki | Kd │  │
              │  └──────┬────────┘  │
              │         │ PWM duty  │
              │         ▼           │
              │  ┌─────────────┐   │
              │  │  SSR Driver  │   │
              │  │  (PWM pin)   │   │
              │  └──────┬───────┘   │
              │         │           │
              │  ┌──────▼──────┐    │
              │  │    LCD/OLED │    │ ──▶  SD Card
              │  │  live graph │    │      (CSV log)
              │  └─────────────┘    │
              └─────────────────────┘
                         │ PWM
                         ▼
              ┌─────────────────────┐
              │  Solid State Relay  │
              │   → Heating Element │
              └─────────────────────┘
```

## 📬 Contact

Built by [Giorgos Stavaras](https://geosta-engineer.github.io/gs-portfolio/)
