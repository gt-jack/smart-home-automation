# Smart Home Automation (Arduino)

A **group college project** built with **Arduino UNO**, **fully assembled and soldered on a Zero PCB (perfboard)** for a compact, sturdy, and reliable hardware build. Developed and tested using **Arduino IDE** and **Wokwi Simulator**.

**Team Members**: Giritharan R, Nishanth R, Gokul S, Keerthi JP

![Smart Home Automation Hardware](image.png)

## Key Features

- **Soldered Zero PCB Build**: All modules, sensors, relays, LCD, and buzzer are wired and soldered cleanly onto a single zero PCB (perfboard) instead of a temporary breadboard.
- **IR Sensor for Intruder Detection**: Detects motion/intrusion and triggers an instant audible buzzer alert.
- **LDR Sensor for Automatic Lights**: Automatically switches the street/room light ON or OFF through the relay module based on ambient light levels.
- **Temperature & Humidity Monitoring (DHT11)**: Continuously reads ambient temperature and humidity and updates a **16x2 I2C LCD (`0x27`)**.
- **High-Temperature Overheat Alert**: Triggers the buzzer and displays `"HIGH TEMPERATURE ALERT ACTIVATED!"` on the LCD when temperature exceeds `40°C`.
- **Serial Command Control**: Supports serial commands (`9600` baud) for manual relay and fan control (designed for voice/desktop assistant integration such as `JARVIS` / `FRIDAY`) plus a silent logging mode.

## Hardware Components

- Arduino UNO
- Zero PCB (Perfboard) — soldered assembly
- 4-Channel Relay Module (active-LOW)
- 16×2 I2C LCD Display (`0x27`)
- DHT11 Temperature & Humidity Sensor
- IR Obstacle / Motion Sensor (Intruder Detection)
- LDR Sensor Module (Automatic Lighting)
- Active Buzzer

## Pin Configuration (`123.ino`)

| Component | Arduino Pin | Purpose |
| :--- | :---: | :--- |
| `LDR_DO_PIN` | `D2` | Digital LDR input for automatic light control |
| `DHTPIN` | `D3` | DHT11 temperature & humidity sensor |
| `BUZZER_PIN` | `D4` | Intruder & overheat buzzer alert |
| `FAN_PIN` | `D5` | Fan control output (active-LOW) |
| `IR_PIN` | `D6` | IR sensor input for intruder detection |
| `RELAY_PIN` | `D7` | Relay 1 — automatic LDR light |
| `RELAY2_PIN` | `D8` | Relay 2 — manual / serial command light |
| `MOTOR` | `D9` | Motor control output |
| I2C LCD (`0x27`) | `A4 (SDA)`, `A5 (SCL)` | Live temperature, humidity, light status & alerts |

## Tools & Platforms

- **Arduino IDE** (`DHT`, `Wire`, and `LiquidCrystal_I2C` libraries)
- **Wokwi Simulator**
- **Zero PCB (Perfboard)** soldering & bench testing

## Serial Commands (`9600` baud)

| Command | Action |
| :--- | :--- |
| `relay2 on` | Turns manual light (Relay 2) ON |
| `relay2 off` | Turns manual light (Relay 2) OFF |
| `fan on` | Turns fan ON |

*(See `123.ino` for full command handling and `silentMode` logging.)*

## Screenshots

| View 1 | View 2 |
| :---: | :---: |
| ![Screenshot 1](Screenshot%202025-09-07%20083907.png) | ![Screenshot 2](Screenshot%202025-09-07%20083945.png) |

## Links

- **LinkedIn Post**: [View Project Post on LinkedIn](https://www.linkedin.com/posts/giritharan-r-776338336_arduino-iot-ai-activity-7360480902537179136-eg3w?utm_source=share&utm_medium=member_desktop&rcm=ACoAAFRpMUoBf-r2CYBli2Lhs4Dz4WAXTX1FR3w)
- **Author**: Giritharan R. (`@gt-jack`)