# IoT Smart Energy Meter ⚡

## Project Overview
The IoT Smart Energy Meter is an ESP32-based energy monitoring system designed to measure and monitor electrical parameters in real time.

The system measures AC voltage, current, power consumption, total energy usage, and estimated electricity cost. It uses the Blynk IoT platform for remote monitoring and Telegram notifications for periodic energy reports.

## Features
- Real-time voltage monitoring
- Current measurement using ACS712
- AC voltage measurement using ZMPT101B
- Power and energy consumption calculation
- Electricity cost estimation
- 16x2 I2C LCD display
- Blynk IoT cloud integration
- Telegram energy reports
- EEPROM-based energy data storage
- EEPROM write protection to reduce unnecessary writes
- Hardware button for voltage calibration and data reset

## Hardware Components
- ESP32 Development Board
- ACS712 Current Sensor
- ZMPT101B Voltage Sensor
- 16x2 I2C LCD Display
- Push Button
- Connecting Wires
- Power Supply

## Software and Libraries
- Arduino IDE
- Blynk IoT
- WiFi.h
- BlynkSimpleEsp32.h
- LiquidCrystal_I2C.h
- ACS712.h
- ZMPT101B.h
- EEPROM.h
- HTTPClient.h
- ArduinoJson.h

## Working Principle
The ACS712 sensor measures the electrical current, while the ZMPT101B sensor measures AC voltage. The ESP32 processes these readings to calculate power, energy consumption, and estimated electricity cost.

The readings are displayed on an LCD screen and transmitted to the Blynk cloud platform. Telegram integration provides periodic energy reports. EEPROM stores accumulated energy data even after the system is restarted.

## Team Details

**Team Name:** Velora

**Team Members:**
1. Sakthi P
2. Tharsun S P
3. Nikesh R
4. Iyyapan S
5. Sakthi Ganesh GS

## Project Supervisor
Soundarya Lakshmi

## Project Version
1.3.0

---
Developed as an academic IoT project.
