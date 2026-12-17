
# ⛽ Petrol Adulteration Detection System

![ESP32](https://img.shields.io/badge/Microcontroller-ESP32-blue)
![Embedded C](https://img.shields.io/badge/Language-Embedded_C%2FC%2B%2B-orange)
![IoT](https://img.shields.io/badge/Technology-IoT-green)
![Arduino](https://img.shields.io/badge/IDE-Arduino_IDE-00979D)
![Blynk](https://img.shields.io/badge/Platform-Blynk_IoT-brightgreen)
![Project](https://img.shields.io/badge/Project-Final_Year-purple)

## 📌 Project Overview

The **Petrol Adulteration Detection System** is an IoT-based embedded system developed to identify possible fuel adulteration using a load cell-based mass measurement technique.

The system measures the mass of a fixed **50 mL fuel sample** and compares it with experimentally calibrated reference values to classify the sample.

The results are displayed on a **16×2 LCD** and monitored remotely through the **Blynk IoT mobile application**.

This project combines embedded programming, sensor interfacing, hardware integration, calibration and wireless communication to address a real-world engineering problem.

---

## 🎯 Project Objectives

- Develop a low-cost fuel adulteration detection prototype.
- Identify pure petrol, kerosene-mixed petrol and ethanol-mixed petrol within calibrated conditions.
- Measure fuel mass using a load cell.
- Process sensor data using ESP32.
- Display results locally and remotely.
- Implement automatic relay-based adulteration indication.

---

## ⚙️ Key Features

- ESP32-based embedded system.
- 500 g load cell for mass measurement.
- 24-bit analog-to-digital conversion using HX711.
- Automatic tare calibration during initialization.
- Average of 10 sensor readings for improved stability.
- Threshold-based fuel classification.
- Real-time LCD output.
- Wireless monitoring using Blynk IoT.
- Automatic relay control.
- No-fuel and out-of-range detection.
- Compact and low-cost prototype.

---

## 🧰 Hardware Components

| Sr. No. | Component | Specification | Purpose |
|---|---|---|---|
| 1 | ESP32 DevKit | 30 Pin | Data processing and Wi-Fi communication |
| 2 | Load Cell | 500 g | Fuel mass measurement |
| 3 | HX711 | 24-bit ADC | Signal amplification and conversion |
| 4 | LCD Display | 16×2 I2C | Local result display |
| 5 | Relay Module | Single Channel | Adulteration indication |
| 6 | Power Supply | 5V USB | System power |
| 7 | Fuel Container | Fixed 50 mL sample | Sample measurement |
| 8 | Jumper Wires | As required | Hardware connections |

---

## 💻 Software & Technologies

| Technology | Application |
|---|---|
| Embedded C/C++ | Microcontroller programming |
| Arduino IDE | Code development and uploading |
| Blynk IoT | Remote monitoring |
| Wi-Fi | Wireless data transmission |
| I2C | LCD communication |
| HX711 Interface | Digital sensor data acquisition |
| Threshold Algorithm | Fuel classification |

---

## 📐 Working Principle

The system works on the principle of mass variation for a fixed volume of liquid.

Different fuel compositions can have different densities. Therefore, changes in the mass of a fixed-volume fuel sample can be used as an indicator of possible adulteration.

### Density Formula

```
Density = Mass / Volume

ρ = m / V

Where:

ρ = Density (g/mL)
m = Mass (g)
V = Volume (mL)
```

Since the sample volume remains constant at 50 mL, the implemented program directly compares the measured mass with calibrated threshold values.

---

## 🔄 System Architecture

```mermaid
flowchart TD
    A["Fuel Sample - 50 mL"] --> B["500 g Load Cell"]
    B --> C["HX711 - 24-bit ADC"]
    C --> D["ESP32 Microcontroller"]
    D --> E["Mass Analysis & Classification"]
    E --> F["16x2 LCD Display"]
    E --> G["Blynk IoT via Wi-Fi"]
    E --> H["Relay Module"]
```

---

## 🔬 Working Procedure

1. Power ON the system using a USB power supply.
2. Initialize ESP32, HX711, LCD and Wi-Fi.
3. Perform tare calibration with the empty sample container.
4. Use a fixed 50 mL fuel sample.
5. Measure the sample mass using the load cell.
6. Convert the analog signal into digital data using HX711.
7. Calculate the average of 10 sensor readings.
8. Compare the measured mass with predefined thresholds.
9. Display the fuel classification on the LCD.
10. Send measurement data to the Blynk IoT application.
11. Activate the relay when a calibrated adulterated sample is identified.

---

## 🔌 Circuit Connections

### Load Cell to HX711

| Load Cell Wire | HX711 Pin |
|---|---|
| Red | E+ |
| Black | E- |
| Green | A+ |
| White | A- |

> Wire colours may vary depending on the load cell manufacturer.

### HX711 to ESP32

| HX711 Pin | ESP32 Pin |
|---|---|
| VCC | 3.3V |
| GND | GND |
| DT / DOUT | GPIO 4 |
| SCK | GPIO 5 |

### I2C LCD to ESP32

| LCD Pin | ESP32 Connection |
|---|---|
| VCC | 5V |
| GND | GND |
| SDA | GPIO 21 |
| SCL | GPIO 22 |

> Use an appropriate bidirectional I2C level shifter if the LCD module has 5V pull-up resistors. ESP32 GPIO pins are not 5V tolerant.

### Relay Module to ESP32

| Relay Pin | ESP32 Connection |
|---|---|
| VCC | 5V |
| GND | GND |
| IN | GPIO 18 |

> Use a 3.3V-compatible relay module. The implemented logic assumes an active-HIGH relay.

All non-isolated modules must share a common ground.

---

## 📊 Experimental Results

The prototype was tested using three different fuel samples of fixed 50 mL volume.

| Fuel Sample | Composition | Observed Mass |
|---|---|---|
| Pure Petrol | 50 mL Petrol | 20.26 – 20.31 g |
| Kerosene Mix | 30 mL Petrol + 20 mL Kerosene | 19.35 – 19.40 g |
| Ethanol Mix | 30 mL Petrol + 20 mL Ethanol | 20.95 – 21.04 g |

These are prototype-specific experimental readings used to develop the classification algorithm.

They are not standardized fuel density values and require further calibration and independent validation.

---

## 🧠 Fuel Classification Algorithm

The ESP32 classifies the sample using the following programmed thresholds.

| Measured Mass | System Output | Relay |
|---|---|---|
| Below 5 g | Put the Fuel | OFF |
| 18.00 – 19.50 g | Kerosene Mix | ON |
| 19.60 – 20.80 g | Pure Petrol | OFF |
| 20.90 – 24.04 g | Ethanol Mix | ON |
| Other Values | Out of Range | OFF |

The system continuously updates the measured mass and classification.

---

## 📟 Sample Output

### Case 1: No Fuel

```
Wt: 0.00 g
Put the Fuel
```

### Case 2: Pure Petrol

```
Wt: 20.30 g
Pure Petrol
```

### Case 3: Kerosene Mixed Petrol

```
Wt: 19.38 g
Kerosene Mix
```

### Case 4: Ethanol Mixed Petrol

```
Wt: 21.00 g
Ethanol Mix
```

### Serial Monitor Output

```
Mass: 20.30 g | Type: Pure Petrol
Mass: 19.38 g | Type: Kerosene Mix
Mass: 21.00 g | Type: Ethanol Mix
```

---

## 📱 Blynk IoT Monitoring

The ESP32 connects to Wi-Fi and transmits measurement data to the Blynk cloud platform.

| Virtual Pin | Data Type | Purpose |
|---|---|---|
| V0 | Double | Fuel mass in grams |
| V1 | String | Fuel classification |

The Blynk dashboard provides:

- Real-time fuel mass monitoring.
- Fuel classification status.
- Wireless access through a mobile application.

---

## 📦 Required Libraries

Install the following libraries and board package in Arduino IDE.

| Library / Package | Purpose |
|---|---|
| HX711 | Load cell interfacing |
| Blynk | IoT communication |
| LiquidCrystal_I2C | LCD interfacing |
| ESP32 by Espressif Systems | ESP32 board support |
| WiFi.h | Wi-Fi connectivity |
| Wire.h | I2C communication |

WiFi.h and Wire.h are included with the ESP32 board package.

---

## 🚀 Installation & Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/Ajinkyamhangore/Petrol-Adulteration-Detection-System.git
```

### Step 2: Open Arduino IDE

Open the project `.ino` file in Arduino IDE.

### Step 3: Install ESP32 Board Package

Navigate to:

```
Tools → Board → Boards Manager
```

Search for:

```
esp32 by Espressif Systems
```

Install the package.

### Step 4: Install Required Libraries

Navigate to:

```
Sketch → Include Library → Manage Libraries
```

Install:

- HX711
- Blynk
- LiquidCrystal_I2C

### Step 5: Configure Blynk and Wi-Fi

Replace the placeholders in the source code with your own credentials.

```cpp
#define BLYNK_TEMPLATE_ID "YOUR_TEMPLATE_ID"
#define BLYNK_TEMPLATE_NAME "Petrol Adulteration Detection System"
#define BLYNK_AUTH_TOKEN "YOUR_AUTH_TOKEN"

char ssid[] = "YOUR_WIFI_NAME";
char pass[] = "YOUR_WIFI_PASSWORD";
```

Never publish actual Wi-Fi passwords or authentication tokens.

### Step 6: Select Board and Port

```
Tools → Board → ESP32 Dev Module
Tools → Port → Available COM Port
```

### Step 7: Upload the Program

Connect the ESP32 using a USB cable and click Upload.

### Step 8: Monitor Output

Open the Serial Monitor and select:

```
Baud Rate: 9600
```

Monitor the results on the LCD, Serial Monitor and Blynk application.

---

## 🔧 Calibration

Calibration is essential for obtaining meaningful mass measurements.

The calibration factor used during prototype development was:

```cpp
float calibration_factor = -7050;
```

The program initializes the load cell using:

```cpp
scale.begin(DT, SCK);
scale.set_scale(calibration_factor);
scale.tare();
```

The calibration factor depends on the load cell, mounting arrangement and hardware setup.

Use known reference weights to verify the readings before testing.

---

## 📁 Project Structure

```
Petrol-Adulteration-Detection-System/
│
├── Code/
│   └── Petrol_Adulteration_Detection_System/
│       └── Petrol_Adulteration_Detection_System.ino
│
├── Circuit_Diagram/
│   └── Circuit_Diagram.png
│
├── Block_Diagram/
│   └── Block_Diagram.png
│
├── Flowchart/
│   └── Flowchart.png
│
├── PCB_Layout/
│   └── PCB_Layout.png
│
├── Hardware_Images/
│   ├── Prototype.jpg
│   ├── LCD_Output.jpg
│   └── Blynk_Output.jpg
│
├── Research_Paper/
│   └── Petrol_Adulteration_Detection_System.pdf
│
├── Presentation/
│   └── Project_Presentation.pptx
│
├── Documentation/
│   └── Operating_Manual.pdf
│
└── README.md
```

---

## 🖼️ Project Gallery

### System Block Diagram

![Block Diagram](Block_Diagram/Block_Diagram.png)

### Circuit Diagram

![Circuit Diagram](Circuit_Diagram/Circuit_Diagram.png)

### System Flowchart

![Flowchart](Flowchart/Flowchart.png)

### Hardware Prototype

![Prototype](Hardware_Images/Prototype.jpg)

### PCB Layout

![PCB Layout](PCB_Layout/PCB_Layout.png)

### LCD Output

![LCD Output](Hardware_Images/LCD_Output.jpg)

### Blynk IoT Dashboard

![Blynk Output](Hardware_Images/Blynk_Output.jpg)

---

## 🛠️ Challenges Faced & Solutions

| Challenge | Solution |
|---|---|
| Capacitive sensing implementation failed | Adopted load cell-based measurement |
| Negative mass readings | Corrected mounting orientation and calibration |
| Unstable sensor readings | Used averaging of multiple readings |
| Fuel classification | Developed experimental threshold ranges |
| Remote monitoring | Integrated ESP32 Wi-Fi with Blynk IoT |
| Limited GPIO availability | Used an I2C LCD interface |

---

## 🌟 Advantages

- Low-cost hardware implementation.
- Simple operating principle.
- Compact and portable prototype.
- Real-time measurement and monitoring.
- Local and remote result display.
- Easy hardware and software integration.
- Expandable system architecture.

---

## 🏭 Potential Applications

- Preliminary fuel quality screening.
- Fuel quality research laboratories.
- Automotive research and development.
- Educational embedded systems projects.
- IoT-based monitoring research.
- Industrial sensor integration demonstrations.

Commercial deployment would require further testing, validation and appropriate safety certification.

---

## ⚠️ Limitations & Safety

- Requires accurate load cell calibration.
- Requires a fixed sample volume.
- Sensitive to temperature and vibration.
- Cannot reliably identify every possible adulterant.
- Cannot determine exact adulteration percentage.
- Mass alone cannot establish chemical composition or fuel purity.
- Experimental readings require further validation.
- Not a replacement for certified laboratory fuel testing.

Petrol is highly flammable. This prototype is not explosion-proof or intrinsically safe. Do not operate exposed electronics or switching relays near petrol vapours.

---

## 🔮 Future Scope

- Temperature compensation using additional sensors.
- Improved calibration and measurement accuracy.
- Detection of different adulteration percentages.
- Multi-sensor fuel quality analysis.
- Machine learning-based classification.
- Cloud database and historical data logging.
- Automated sample measurement.
- Development of a validated custom PCB.
- Industrial-grade enclosure and safety certification.

---

## 📚 Skills & Learning Outcomes

Through this project, I gained practical experience in:

- Embedded C/C++ Programming
- ESP32 Microcontroller Programming
- Sensor Interfacing
- Analog-to-Digital Conversion
- Signal Conditioning
- I2C Communication
- Hardware and Software Integration
- Calibration and Data Acquisition
- IoT and Wireless Communication
- Threshold-Based Classification
- Hardware Troubleshooting
- Embedded System Prototyping
- Technical Documentation

---

## 📄 Project Documentation

- [Research Paper](Research_Paper/Petrol_Adulteration_Detection_System.pdf)
- [Project Presentation](Presentation/Project_Presentation.pptx)
- [Operating Manual](Documentation/Operating_Manual.pdf)
- [Source Code](Code/Petrol_Adulteration_Detection_System/)

---

## 📝 Conclusion

The Petrol Adulteration Detection System demonstrates the practical integration of embedded systems, sensor technology and IoT for preliminary fuel quality analysis.

By combining a load cell, HX711 and ESP32, the prototype classifies experimentally prepared fuel samples and provides local and remote monitoring.

The project highlights practical engineering, hardware troubleshooting, sensor calibration and embedded software development while providing a foundation for future fuel quality monitoring research.

---

## 👨‍💻 Author

**Ajinkya Ananda Mhangore**

B.Tech – Electronics and Telecommunication Engineering

D. Y. Patil College of Engineering and Technology, Kolhapur

Interests: Embedded Systems | Embedded Software | Electronics | Semiconductor Technology | IoT

**GitHub:** [Ajinkyamhangore](https://github.com/Ajinkyamhangore)

---

## 🤝 Contributions

Suggestions, technical improvements and constructive feedback are welcome.

---

## ⭐ Support

If you find this project useful, consider giving this repository a star.

**Thank you for visiting this repository!**
