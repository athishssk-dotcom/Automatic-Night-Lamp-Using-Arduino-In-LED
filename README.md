# Automatic Night Lamp Using Arduino

## 1. Project Overview

The Automatic Night Lamp is an Arduino-based embedded systems project that automatically controls an LED based on the surrounding light intensity.

It uses an LDR (Light Dependent Resistor) sensor to detect the brightness of the environment. When the surroundings become dark, the LED automatically turns ON. When sufficient light is detected, the LED turns OFF.

## 2. Components Required

- Arduino Uno
- LDR (Light Dependent Resistor)
- LED
- 10kΩ resistor
- 220Ω resistor
- Breadboard
- Jumper wires

## 3. Working Principle

The LDR detects the intensity of surrounding light and sends an analog signal to the Arduino.

- **Dark Environment:** The LED turns ON.
- **Bright Environment:** The LED turns OFF.

The Arduino continuously reads the sensor value and controls the LED according to the light intensity.

## 4. Circuit Diagram

The circuit diagram of the Automatic Night Lamp using Arduino is shown below.

![circuit diagram](<WhatsApp Image 2026-12-01 at 1.19.26 PM.jpeg>)

## 5. Arduino Code

The complete Arduino program is available in `sketch.ino`.
## 6. Sensor Reading Interval

The Arduino reads the LDR sensor every 500 milliseconds (0.5 seconds). This allows the system to respond to changes in surrounding light intensity.

## 7. Expected Output

- When the environment becomes dark, the LED turns ON.
- When the environment becomes bright, the LED turns OFF.
- The system continuously monitors the light intensity.

## 8. The Output
The output obtained from the arduino using the code is:

![circuit output 1](<WhatsApp Image 2026-12-01 at 12.54.55 PM (1).jpeg>)

![circuit output 2](<WhatsApp Image 2026-12-01 at 12.54.55 PM.jpeg>)

## 9. Applications

- Automatic street lighting
- Home lighting automation
- Energy-saving lighting systems
- Garden and outdoor lighting

## 10. Conclusion

This project demonstrates the basic interaction between a sensor and an actuator using Arduino. The LDR detects changes in light intensity, and the Arduino controls the LED accordingly.

It provides a simple introduction to embedded systems, sensor interfacing, and automation.

## 11. Technologies Used

- Arduino Uno
- Embedded C/C++
- LDR Sensor
- Arduino IDE

---

**Project Type:** Embedded Systems & IoT – Level 1  
**Project:** Sensor and Actuator  
**Author:** Athish Kumar