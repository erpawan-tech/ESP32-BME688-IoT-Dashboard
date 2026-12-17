# ESP32 BME688 IoT Monitoring Dashboard

An ESP32 sensor node that measures **temperature, humidity, pressure, gas resistance and air quality (BME688)**, **motion (MPU6050)** and **distance (HC-SR04)**, and shows the readings live on the **Foresight IoT Dashboard** over Wi-Fi, together with the battery status.

![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino_IDE-00878F?style=flat&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)

> For the long-term air-quality study (CO, CO2, PM1/2.5/10 logged 24x7 for 8 days, with analysis), see **[ESP32-Environmental-Monitoring-System](https://github.com/erpawan-tech/ESP32-Environmental-Monitoring-System)**.

## How it works

```
BME688 (I2C) ─┐
MPU6050 (I2C) ─┼──> ESP32 ──Wi-Fi──> Foresight IoT Dashboard (live view)
HC-SR04 ───────┘      └── battery voltage
```

| Sensor | Measures |
|---|---|
| BME688 | temperature, humidity, pressure, gas resistance, air-quality index |
| MPU6050 | acceleration and rotation (6-axis) |
| HC-SR04 | distance (ultrasonic) |

## Hardware

- ESP32 development board
- BME688 environmental sensor
- MPU6050 accelerometer / gyroscope
- HC-SR04 ultrasonic sensor
- Battery supply with voltage monitoring

## Software

- Arduino IDE, C/C++ firmware
- Foresight IoT Dashboard for the live display

## Status

Project description only: the firmware, wiring diagram and photos are not in this repository yet.

## Possible extensions

Cloud data logging, anomaly detection on the sensor data, a mobile app.

## License

[MIT](LICENSE) (c) 2026 Pawan Singh.
