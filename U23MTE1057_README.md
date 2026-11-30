# MCT423-arduino-esp32-button-led-project
# MCT 423 Exercise: Push-Button LED Control (Arduino Uno & ESP32)
Name: Fayeoforfi David Ibifubara | Matric No: U23MTE1057

This repository houses the firmware, circuit diagrams, and working video demonstration for the MCT 423 push-button LED control exercise, implemented on both the Arduino Uno and ESP32.

## Overview
Both sketches configure a digital input pin using the internal pull-up resistor (INPUT_PULLUP) to read a tactile push button and switch an external LED:
- Button Pressed: Pulls the input pin LOW and drives the LED pin HIGH (LED ON).
- Button Released: Returns the input pin to HIGH via the internal pull-up and sets the LED pin LOW (LED OFF).

## Pin Configurations & Wiring

### Arduino Uno (Wokwi Exercise)
| Component | Arduino Pin | Connection Details |
| :--- | :--- | :--- |
| Red LED | Pin 5 | Pin 5 -> Current-limiting resistor -> LED Anode (+); LED Cathode (-) -> GND |
| Push Button | Pin 3 | One terminal -> Pin 3 (INPUT_PULLUP); opposite terminal -> GND |

### ESP32 Equivalent
| Component | ESP32 Pin | Connection Details |
| :--- | :--- | :--- |
| Red LED | GPIO 18 | GPIO 18 -> Current-limiting resistor (220 to 330 ohms) -> LED Anode (+); LED Cathode (-) -> GND |
| Push Button | GPIO 19 | One terminal -> GPIO 19 (INPUT_PULLUP); opposite terminal -> GND |

## Repository Contents
- Source Code: Arduino Uno and ESP32 sketch files.
- Circuit Screenshots: Wiring diagrams/screenshots for both the Arduino and ESP32 setups.
- **demo.mp4:** Video demonstration showing the working circuit in action.
