# IoT-Based Smart Food Packaging Monitoring Using KiwisIoT

## Project Overview

This project demonstrates an IoT-based smart food packaging monitoring system using the NodeMCU ESP8266 and KiwisIoT platform. The system monitors food packaging-related environmental conditions and transmits sensor data to an online dashboard through Wi-Fi.

The project helps users remotely observe packaging conditions and supports the development of smart food monitoring and storage solutions.

## Hardware Components

- NodeMCU ESP8266
- Environmental sensor(s)
- Jumper wires
- USB cable
- Power supply

## Software Requirements

- Arduino IDE
- ESP8266 Board Package
- Required Sensor Libraries
- KiwisIoT Arduino Library
- KiwisIoT Dashboard

## Circuit Connections

Connect the sensor(s) to the NodeMCU ESP8266 according to the hardware configuration used in the project.

## Working Principle

The connected sensor(s) collect environmental or food packaging-related data. The NodeMCU ESP8266 reads the sensor values, processes the information, and sends the data to the KiwisIoT cloud platform through Wi-Fi.

The online dashboard allows users to remotely observe sensor readings and monitor packaging-related conditions. This approach provides a simple IoT-based solution for monitoring food packaging environments.

## KiwisIoT Dashboard

- Monitor food packaging-related sensor data remotely.
- Visualize sensor readings through dashboard widgets.
- Observe environmental changes.
- Access monitoring information online.

## Configuration

Update your Wi-Fi credentials and KiwisIoT Topic ID in the Arduino program.

```cpp
const char* ssid = "YOUR_WIFI_NAME";
const char* pass = "YOUR_WIFI_PASSWORD";
const char* topic = "YOUR_TOPIC_ID";
```

## Applications

- Smart food packaging
- Food quality monitoring systems
- Food storage monitoring
- Food supply chain monitoring
- Smart packaging research
- IoT-based food safety systems

## Project Reference

**Hackster.io Project:**  
[IoT-Based Smart Food Packaging Monitoring Using KiwisIoT](https://www.hackster.io/harispidy07/iot-based-smart-food-packaging-monitoring-using-kiwisiot-3bf589)

**KiwisIoT Platform:**  
https://kiwisiot.in/

**KiwisIoT GitHub Repository:**  
https://github.com/Kiwistron/KiwisIoT-Projects

## Author

**Hariprasath S**

GitHub: https://github.com/harispidy07

---

_Making food packaging monitoring smarter with IoT technology._
