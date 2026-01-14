# 🌱 Smart Agro-IoT Station: Precision Irrigation System

![Status](https://img.shields.io/badge/Status-Prototype-orange)
![Hardware](https://img.shields.io/badge/Hardware-ESP32%20%7C%20Raspberry%20Pi-blue)
![Language](https://img.shields.io/badge/Code-C%2B%2B%20%7C%20Python-green)

## 📖 Abstract
This project was developed as a final assignment for the **Agrotech** course at the Faculty of Agriculture. 
The system is an IoT-based meteorological station designed to calculate **Evapotranspiration ($ET_0$)** in real-time using the **FAO-56 Penman-Monteith** equation.

The goal is to provide precise irrigation recommendations by measuring environmental water loss and subtracting local rainfall, implementing a "Smart Water Management" approach.

## ⚙️ System Architecture
The system utilizes an **Edge Computing** architecture divided into two layers:

1.  **Sensing Node (ESP32):** * Collects data from digital (I2C) and analog sensors.
    * Uses an ADS1115 ADC for high-precision sampling.
    * Displays real-time raw data on a local OLED screen.
    * Transmits data via WiFi (HTTP POST) to the central server.

2.  **Processing Gateway (Raspberry Pi):**
    * Runs a Python Flask server.
    * Receives raw sensor data.
    * Performs the complex Penman-Monteith mathematical calculations.
    * Determines the final irrigation credit (Irrigation = $ET_0$ - Rainfall).

## 🧮 The Logic: Penman-Monteith Equation
The core of the project is the calculation of reference evapotranspiration ($ET_0$). This formula combines aerodynamic and radiation terms:

$$ET_0 = \frac{0.408\Delta(R_n - G) + \gamma \frac{900}{T + 273} u_2 (e_s - e_a)}{\Delta + \gamma(1 + 0.34 u_2)}$$

**Where:**
* $R_n$: Net radiation (calculated from Pyranometer).
* $T$: Air temperature (from SHT31).
* $u_2$: Wind speed (from Anemometer).
* $e_s - e_a$: Vapor pressure deficit (derived from Humidity & Temp).
* $\Delta$: Slope of the vapor pressure curve.
* $\gamma$: Psychrometric constant.

### 💧 Irrigation Calculation
The final decision logic:
> **Irrigation Need (mm) = $ET_0$ (Evaporation) - Rainfall (mm)**

## 🛠️ Hardware Bill of Materials (BOM)

| Component | Function | Interface |
| :--- | :--- | :--- |
| **ESP32 DevKit V1** | Main Microcontroller | WiFi / I2C |
| **Raspberry Pi 4** | Processing Server | Linux / Python |
| **SHT31** | Temperature & Humidity Sensor | I2C (0x44) |
| **ADS1115** | 16-bit Analog-to-Digital Converter | I2C (0x48) |
| **Anemometer** | Wind Speed Sensor | Analog (0-5V) |
| **Pyranometer** | Solar Radiation Sensor | Analog |
| **MH-RD** | Rain Sensor | Analog |
| **OLED 0.96"** | Local Display | I2C (0x3C) |

## 🔌 Wiring & Pinout

The sensors communicate via an I2C bus and the ADS1115 expander.

### ESP32 GPIO Mapping
* **3.3V / GND:** Common power rail
* **GPIO 21 (SDA):** I2C Data Line
* **GPIO 22 (SCL):** I2C Clock Line

### ADS1115 Analog Inputs
Due to the ESP32's non-linear ADC, we use the ADS1115 for precision reading:
* **A0:** Wind Sensor (Anemometer)
* **A1:** Solar Radiation (Pyranometer)
* **A2:** Rain Sensor
🔌 ADS1115 Wiring Diagram
Below is the connection schematic for the analog sensors via the ADS1115 ADC:

![ADS1115 Connection Schematic](WhatsApp Image 2026-01-07 at 19.22.36.jpeg "ADS1115 Wiring")

*Note: Ensure common ground between the external sensor power supply and the ESP32.*

## 💻 Installation & Usage

### 1. ESP32 Firmware (Client)
The firmware is written in C++ (PlatformIO/Arduino).
**Required Libraries:**
* `Adafruit SHT31 Library`
* `Adafruit ADS1X15`
* `U8g2`

### 2. Raspberry Pi Server (Backend)
The backend runs on Python 3 using the Flask framework.

**Setup:**
```bash
# Install Flask
pip install flask

# Run the server
python3 server.py
