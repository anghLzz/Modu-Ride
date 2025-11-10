# Modu-Ride

The **Moduride** project is a modular smart bicycle system developed as part of the **PoliHack** competition.  
It aims to enhance rider safety and provide real-time performance data through two independent but complementary embedded modules:  
a **turn signaling system** and a **speedometer system**.  
Both modules are based on microcontrollers and sensors, ensuring energy efficiency, reliability, and an intuitive user experience.

---

## Overview

The project integrates electronic components commonly used in IoT and embedded systems to improve cycling safety and awareness.  
Each module can function independently or as part of a larger smart bicycle ecosystem.

1. **Turn Signal Module** – manages left and right turn indicators using buttons and LEDs.  
   It interprets short and long button presses to trigger brief or continuous blinking signals.

2. **Speedometer Module** – measures and displays real-time speed using a Hall effect sensor and a 16x2 I2C LCD screen.  
   It calculates wheel rotation frequency and converts it to km/h with digital filtering for smooth and realistic readings.

---

## Modules Description

### 1. Turn Signal Module

**Main components**
- 2 push buttons (left and right)
- 2 LEDs (left and right indicators)
- ESP32 microcontroller or similar board

**Key features**
- Short press: 7 blinks (temporary signal)
- Long press: continuous blinking until canceled
- Automatic cancellation when opposite direction is pressed
- Debounce and timing handled via non-blocking code (`millis()`)

**Core logic**
- Each side’s LED blinks asynchronously with timing control.
- Both signals cannot be active simultaneously — activating one cancels the other.

---

### 2. Speedometer Module

**Main components**
- Hall effect sensor mounted near the wheel magnet  
- 16x2 I2C LCD display  
- ESP32 or Arduino-compatible board

**Key features**
- Real-time speed calculation based on wheel circumference and pulse intervals  
- Debouncing and interrupt-based pulse detection for precision  
- Speed smoothing using a configurable filtering factor  
- Safe speed limit (ignored above a set threshold)  
- Display refresh rate optimized for readability

---

---

## Components List

- ESP32 / Arduino microcontrollers  
- Push buttons (x2)  
- LEDs (x2)  
- Hall effect sensor  
- 16x2 I2C LCD display  
- Wheel magnet  
- Breadboard, resistors, jumper wires, 5V power supply

---

## Advantages

- Enhanced cyclist safety with clear visual signaling  
- Accurate and smooth real-time speed monitoring  
- Modular and low-power design  
- Expandable architecture for future smart-bike features (e.g. BLE, GPS, lighting control)

---

## Project Structure

Moduride/
  
  turn_signal/        - Code for the turn signaling module  
  speedometer/        - Code for the speed measurement module  
  docs/               - Schematics, photos, and presentation materials  
  README.md           - Main documentation file

---

## Future Improvements

- Integration of both modules under a single ESP32 unit  
- Bluetooth connectivity for smartphone monitoring  
- Battery status display and power management  
- Data logging and companion mobile app

---

## Author

Bodan Anghel-Dan, Dirjan Beniamin, Boariu Denis and Caluser Ciprian
Faculty of Electrical Engineering  
Developed during participation in the **PoliHack** competition  
Technical University of Cluj-Napoca
