The system is built around the **ESP32-WROOM-32 microcontroller** and includes sensor interfaces, communication modules, and power regulation circuits. 
![Board](image.png)
Design by Altium Design.

# Project Objectives

The objectives of this project are:

- Design a **3.3V power regulation circuit**
- Interface **ESP32-WROOM-32 MCU**
- Measure **AC current using current sensors**
- Implement **board addressing using DIP switches**
- Implement **RS-485 communication**
- Design **LED indicator circuits**
- Integrate all components into a **compact PCB layout**

This project integrates knowledge from:

- Analog circuits
- Power electronics
- Embedded systems
- PCB design

## Hardware
Main subsystems:

- **Power Supply**
  - 100–240VAC input
  - HLK-5M05 AC-DC module
  - 5V rail
  - Local regulation for ESP32

- **Microcontroller**
  - ESP32-WROOM-32E
  - WiFi + Bluetooth connectivity

- **Communication**
  - LoRa module (Ra-02)

- **Sensors**
  - SHT3x temperature and humidity sensor interface

- **User Interface**
  - DWIN HMI display interface
  - Status LEDs
  - Boot / Reset buttons

- **Control**
  - Relay driver for AC load switching

# Applications

This board can be used for:

- Smart Home Controller
- Smart Switch
- IoT Environmental Monitoring
- Remote Device Control
- Industrial IoT Node

# Development Tools

Recommended tools:

- Altium Designer
- VSCode with ESP-IDF Enviroment
- Arduino Framework

