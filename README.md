# TPS54302 Buck Converter Design

<div align="center">

### High-Efficiency 5V / 3A Synchronous DC-DC Buck Converter

Designed using **Texas Instruments TPS54302**

Simulation • PCB Design • Power Electronics • Embedded Hardware

</div>


# Overview

This project presents the complete design, simulation, PCB development, and validation of a **high-efficiency synchronous buck converter** using the **Texas Instruments TPS54302** switching regulator.

The converter accepts an input voltage from **10V to 24V** and provides a regulated **5V output capable of delivering up to 3A** of continuous load current.

Unlike conventional LM2596-based buck converters, this design utilizes modern synchronous rectification technology, integrated protection features, and Frequency Spread Spectrum (FSS) to achieve high efficiency while minimizing EMI.

The complete workflow includes

- Engineering calculations
- Component selection
- TI WEBENCH simulation
- KiCad schematic design
- PCB layout
- Performance analysis
- Hardware fabrication
- Testing


# Project Objectives

- Design a compact 5V DC-DC Buck Converter
- Achieve efficiency greater than 90%
- Deliver continuous 3A output current
- Minimize PCB footprint
- Reduce EMI using Frequency Spread Spectrum
- Follow industry-standard PCB layout practices


# Features

- TPS54302 Synchronous Buck Converter
- 10V – 24V Input Voltage
- Regulated 5V Output
- Continuous 3A Output Current
- High Efficiency (91.1%)
- Integrated High-side & Low-side MOSFETs
- Frequency Spread Spectrum (FSS)
- Soft Start
- Thermal Shutdown
- Over Current Protection
- Output Over Voltage Protection
- Compact PCB Design
- Low Output Ripple
- Optimized for Embedded Systems


# Specifications

| Parameter | Value |
|-----------|--------|
| Input Voltage | 10V – 24V |
| Output Voltage | 5V |
| Maximum Output Current | 3A |
| Efficiency | 91.1% |
| Switching Frequency | 570 kHz |
| Controller IC | TPS54302 |
| PCB Size | 10 mm × 30 mm |
| PCB Layers | 2 |
| Simulation Tool | TI WEBENCH |
| PCB Software | KiCad |


# System Architecture

                     10V – 24V Input
                            │
                            │
                     Input Capacitor
                         (10µF)
                            │
                            ▼
              ┌───────────────────────────┐
              │       TPS54302 IC         │
              │                           │
              │  • Peak Current Control   │
              │  • PWM Controller         │
              │  • High-Side MOSFET       │
              │  • Low-Side MOSFET        │
              │  • Soft Start             │
              │  • OCP / OVP / Thermal    │
              │  • Frequency Spread Spec. │
              └─────────────┬─────────────┘
                            │
                      SW (Switch Node)
                            │
                            ▼
                    14µH Power Inductor
                            │
                            ▼
                Output Capacitors (2×47µF)
                            │
                            ▼
                  Regulated 5V Output
                     (Up to 3A Load)
                            │
                            ▼
                  ESP32 / Sensors / Rover



# Design Workflow

Requirements
      │
      ▼
Component Calculations
      │
      ▼
TI WEBENCH Simulation
      │
      ▼
Schematic Design (KiCad)
      │
      ▼
PCB Layout
      │
      ▼
Design Rule Check
      │
      ▼
PCB Fabrication
      │
      ▼
Assembly & Soldering
      │
      ▼
Testing & Validation



# Component Selection

| Component  | Value |
|------------|-------|
| TPS54302 | Buck Converter IC |
| Inductor | 14µH / 4A |
| Input Capacitor | 10µF |
| Output Capacitors | 2 × 47µF |
| Bootstrap Capacitor | 100nF |
| Feed Forward Capacitor | 91pF |
| Feedback Resistors | 100kΩ / 13.7kΩ |
| UVLO Divider | 511kΩ / 105kΩ |


# Simulation

The converter was simulated using **Texas Instruments WEBENCH Power Designer** before PCB development.

Simulation included

- Startup Analysis
- Output Ripple
- Efficiency
- Inductor Current
- Voltage Regulation
- Soft Start Verification


# Simulation Results

| Parameter | Result |
|-----------|---------|
| Output Voltage | 4.972V |
| Efficiency | 91.1% |
| Output Ripple | 3.3mV |
| Startup Time | ~6ms |
| Peak Inductor Current | 3.45A |


# PCB Design

The PCB was designed completely in **KiCad** following high-frequency switching power supply layout guidelines.

### PCB Features

- 2-Layer PCB
- Continuous Ground Plane
- Short High Current Loops
- Compact Component Placement
- Optimized Feedback Routing
- Low EMI Layout
- Thermal Optimization

PCB Dimensions

10 mm × 30 mm

# Hardware Validation

The fabricated PCB has been successfully

- PCB Fabricated
- Components Soldered
- Power Tested
- Output Voltage Verified
- Efficiency Validated
- Load Tested


# Performance Summary

| Specification | Target  | Achieved |
|---------------|---------|-----------|
| Input Voltage  | 10-24V | ✅ |
| Output Voltage | 5V | 4.972V |
| Output Current | 3A | 3A |
| Efficiency | >90% | 91.1% |
| Ripple | <50mV | 3.3mV |
| Startup Overshoot | None | None |


# Applications

- Embedded Systems
- ESP32 Development Boards
- Raspberry Pi
- Robotics
- Autonomous Rovers
- Industrial Electronics
- Automotive Electronics
- Sensor Nodes
- IoT Devices
- Drone Electronics


# Gallery

![alt text](Images/3d_front.png)
![alt text](Images/3d_back.png)
![alt text](Images/schematic.png)


# Future Improvements

- Adjustable Output Voltage
- Current Monitoring
- Thermal Analysis
- EMI Compliance Testing
- Multiple Output Rails
- Digital Telemetry
- CAN Enabled Power Module


# Learning Outcomes

This project provided practical experience in

- Power Electronics
- DC-DC Converter Design
- Switching Regulators
- PCB Design
- KiCad
- TI WEBENCH
- Component Selection
- PCB Layout Optimization
- EMI Reduction Techniques
- Embedded Hardware Design
- Hardware Testing


# Acknowledgements

This project was carried out as a **Field Project (FP)** at **Veermata Jijabai Technological Institute (VJTI), Mumbai**.


# Authors

**Krish Sitafale**

Electronics & Telecommunication Engineering

Veermata Jijabai Technological Institute (VJTI)


## License

This project is intended for educational and research purposes.


⭐ If you found this project helpful, consider starring the repository!