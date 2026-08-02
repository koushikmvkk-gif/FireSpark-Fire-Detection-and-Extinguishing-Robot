# 🔥 FireSpark - Fire Detection and Extinguishing Robot

<div align="center">

![Platform](https://img.shields.io/badge/Platform-Arduino-blue)
![Language](https://img.shields.io/badge/Language-C%2B%2B-orange)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

**An Intelligent Fire Detection and Suppression Robot using Arduino**

Detect • Navigate • Extinguish

</div>

---

# 📖 Overview

**FireSpark** is an autonomous firefighting robot designed to detect flames, navigate toward the fire source, and automatically extinguish it using a water pump mechanism.

The robot combines embedded control, sensor-based navigation, and automated fire suppression into a compact robotic platform. It can also operate in **manual mode** using an RC controller, allowing users to take control whenever required.

FireSpark demonstrates the practical application of robotics in fire safety, disaster response, and industrial automation.

---

# 🎯 Problem Statement

Small fire accidents often occur in places where immediate human intervention is difficult or unsafe.

FireSpark aims to provide an intelligent robotic solution capable of:

- Detecting fire automatically
- Moving toward the fire source
- Activating a water pump
- Extinguishing the fire
- Allowing manual override whenever necessary

---

# ✨ Features

- 🔥 Automatic flame detection
- 🤖 Autonomous navigation toward fire
- 💧 Automatic water pump activation
- 🎮 Manual RC override mode
- ⚡ Arduino-based embedded control
- 🚗 Differential drive robotic chassis
- 🔋 Battery powered operation
- 🛠 Expandable architecture for future upgrades

---

# 🧰 Hardware Components

| Component | Quantity |
|-----------|----------|
| Arduino Uno | 1 |
| Flame Sensor Module | 1 |
| L298N Motor Driver | 1 |
| DC Gear Motors | 2 / 4 |
| Robot Chassis | 1 |
| Water Pump | 1 |
| Relay Module | 1 |
| Water Tank | 1 |
| Battery Pack (7.4V–12V) | 1 |
| Wheels | 2 / 4 |
| Jumper Wires | As Required |
| RC Control Module (Optional) | 1 |

---

# 🏗️ System Architecture

```
              Flame Sensor
                   │
                   ▼
             Arduino Uno
        ┌──────────┴──────────┐
        │                     │
        ▼                     ▼
 Motor Driver            Relay Module
        │                     │
        ▼                     ▼
    DC Motors            Water Pump
        │                     │
        └──────────┬──────────┘
                   ▼
         Fire Detection & Suppression
```

---

# ⚙️ Working Principle

1. Flame sensor continuously monitors the surroundings.
2. When fire is detected, the Arduino processes the sensor signal.
3. The robot starts moving toward the detected flame.
4. Once it reaches the target distance:
   - Stops the motors
   - Activates the relay
   - Turns ON the water pump
5. Water is sprayed onto the fire.
6. Manual RC control can override autonomous operation whenever required.

---

# 🔌 Circuit Connections

## Flame Sensor

| Flame Sensor | Arduino |
|--------------|----------|
| VCC | 5V |
| GND | GND |
| DO | D2 |

---

## Motor Driver (L298N)

| L298N | Arduino |
|--------|----------|
| IN1 | D3 |
| IN2 | D4 |
| IN3 | D5 |
| IN4 | D6 |

---

## Relay Module

| Relay | Arduino |
|--------|----------|
| IN | D7 |
| VCC | 5V |
| GND | GND |

---

## Water Pump

```
Battery
   │
 Relay
   │
Water Pump
```

---

# 📂 Project Structure

```
FireSpark/
│
├── Arduino_Code/
│   └── FireSpark.ino
│
├── Circuit_Diagram/
│   └── Circuit.png
│
├── Images/
│   ├── Robot.jpg
│   ├── Prototype.jpg
│   └── Working.jpg
│
├── Block_Diagram/
│   └── Architecture.png
│
├── Documentation/
│   └── FireSpark_Report.pdf
│
└── README.md
```

---

# 🚀 How It Works

```
Robot Starts
      │
      ▼
Read Flame Sensor
      │
      ▼
Fire Detected?
 ┌────┴─────┐
 │          │
No         Yes
 │          │
 │     Move Toward Fire
 │          │
 │          ▼
 │    Stop Robot
 │          │
 │          ▼
 │   Activate Water Pump
 │          │
 └──────────┘
```

---

# 💻 Software Used

- Arduino IDE
- Embedded C/C++
- Arduino Libraries

---

# 📷 Project Demonstration

You can include:

- Robot Images
- Circuit Diagram
- Wiring Diagram
- Working Video
- Demonstration GIF

Example:

```
Images/
Working/
Videos/
```

---

# 🌍 Applications

- Educational Robotics
- Embedded Systems Learning
- Industrial Safety
- Warehouse Monitoring
- Laboratory Fire Safety
- Firefighting Robot Research
- Disaster Response Prototypes

---

# 📈 Future Improvements

- 🔥 Multiple flame sensors for directional detection
- 🌡️ Thermal camera integration
- 💨 Smoke and gas detection sensors
- 📡 ESP32 IoT notifications
- 📷 ESP32-CAM live monitoring
- 🤖 AI-based fire localization
- 🛰 GPS tracking
- 📱 Mobile application control
- ☁ Cloud monitoring dashboard
- 🧠 Autonomous path planning using SLAM

---

# 🎯 Learning Outcomes

This project demonstrates:

- Arduino Programming
- Embedded Systems
- Sensor Interfacing
- Motor Control
- Relay Switching
- Robotics
- Fire Detection Systems
- Autonomous Navigation
- Automation
- Embedded Safety Applications

---

# 📸 Screenshots

Add project images here.

```
Robot Prototype

Circuit Diagram

Working Demonstration

Fire Extinguishing
```

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a new branch

```
git checkout -b feature-name
```

3. Commit changes

```
git commit -m "Added new feature"
```

4. Push

```
git push origin feature-name
```

5. Open a Pull Request

---

# ⭐ Support

If you found this project useful, please consider giving it a ⭐ on GitHub.

It helps support future robotics and embedded systems projects.

---

# 📜 License

This project is licensed under the MIT License.

---

<div align="center">

## 🔥 FireSpark

### Intelligent Fire Detection and Extinguishing Robot

**Designed and Developed by Koushik M**

*Making robotics safer through intelligent automation.*

⭐ Star this repository if you like the project!

</div>
