# Hi, I'm Luis Moran 👋

**Robotics Engineering & Digital Systems student at Tecnológico de Monterrey**, focused on embedded systems, real-time control and vehicle communication (CAN).

📍 Monterrey, Mexico · 🔎 Looking for **embedded systems / robotics test engineering internships**
🗣️ Spanish · English · Portuguese · French

---

## 🔭 Currently working on

**Olympus**, a rover for the University Rover Challenge (URC)

---

## 🛠️ Tech stack

| Area | Tools |
|---|---|
| **Languages** | C · C++ · Python · MicroPython · VHDL · ARM/LEGv8 assembly · C# |
| **Embedded** | STM32 (CubeIDE) · Raspberry Pi Pico 2 W (Pico SDK) · Pololu Zumo 2040 · ESP32 / ESP8266 · FreeRTOS · embedded Linux |
| **Communication** | CAN (MCP2515, J1939) · I2C · SPI · UART · MQTT · Wi-Fi/UDP |
| **Hardware** | KiCad · Flux AI · Quartus Prime (FPGA) |
| **Control & simulation** | PID tuning · Regulated Pure Pursuit (path following) · MATLAB / Simulink · ROS 2 |
| **Vision & data** | OpenCV · ArUco tracking · InfluxDB · Grafana · Node.js · MySQL |

---

## 🚜 Featured projects

### [zumo-pico-projects](https://github.com/Modios10/zumo-pico-projects) — AgroZumo
Autonomous robot navigation over CAN. A ceiling camera tracks an ArUco marker to get the robot's x, y and heading; a Pico 2 W receives that over Wi-Fi/UDP and forwards it on a CAN bus through a **custom 2-layer CAN shield PCB I designed in KiCad** (MCP2515 + TJA1051); a Zumo 2040 follows waypoints with a tuned Regulated Pure Pursuit controller. Also includes microphone tone detection with Goertzel and FFT.
`C` `Pico SDK` `CAN` `KiCad` `control`

### [Tractor_freeRTOS](https://github.com/Modios10/Tractor_freeRTOS)
Tractor control and telemetry system. An STM32 Nucleo-F103RB runs FreeRTOS tasks (scheduled with Rate Monotonic analysis) for sensor inputs, motor control and USART telemetry. A Raspberry Pi monitors the driver's face with OpenCV and streams real-time RPM, speed, acceleration, gear and driver state over MQTT to an InfluxDB + Grafana dashboard.
`C` `STM32` `FreeRTOS` `OpenCV` `MQTT` `Grafana`

### [Seguidor_de_linea](https://github.com/Modios10/Seguidor_de_linea) — 🏆 LARC finalist
ESP32 line-following robot with PID control. Finalist in the TIR Line Follower category at the Latin American Robotics Competition (LARC) 2025.
`ESP32` `PID` `Arduino`

### [Tractor-bros](https://github.com/Modios10/Tractor-bros)
FPGA + Unity integration: a 2D farming game ("Super Tractor Bros") controlled by custom hardware over serial, with a homemade PCB controller.
`C#` `Unity` `FPGA` `PCB`

### Also built
- **Thermal control system**: real-time PID tuning, compared using ISE / IAE / ITAE indices
- **IoT Smart Trash Can**: ESP8266 with 5 sensors, 5 actuators, OLED display, Node.js API and MySQL


---

## 📫 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Luis%20Moran%20Montejo-0A66C2?logo=linkedin)](https://www.linkedin.com/in/luis-moran-montejo-6098342b1/)  
✉️ luismomo2016@gmail.com
