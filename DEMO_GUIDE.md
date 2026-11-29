# Final Review Demonstration Guide

## Suggested 3–4 minute flow

### 1. Introduce the project (20 seconds)
"This software is an interactive digital twin for our Smart Window Protection System. The poster's concept is based on an ultrasonic sensor detecting an object near a window. The Arduino Uno processes the sensor signal and activates the LED, buzzer and LCD as user alerts."

### 2. Show the bus model (40 seconds)
- Rotate the 3D bus using the mouse.
- Select different window zones W1–W6.
- Explain that the expanded bus scenario assigns one complete HC-SR04 board to each window.
- Point out that each HC-SR04 board contains two transducer cans: TX and RX. They are two parts of one sensor module, not two separate sensor modules.

### 3. Explain the sensor internals (50 seconds)
- Open **Sensor Explorer**.
- Show the assembled module, then the exploded view.
- Explain the PCB, transmitter (T), receiver (R), timing/control electronics and four-pin header.
- Use the pinout table: VCC, TRIG, ECHO and GND.
- Explain that the module sends an ultrasonic burst and uses the returned echo time to estimate distance.

### 4. Connect to the actual prototype (40 seconds)
- Open **Prototype Bench**.
- Show the Arduino Uno, breadboard, HC-SR04 module and LCD reconstruction.
- Show the original prototype photograph cropped from the Project Prototype panel in your poster.
- Explain the poster's output path: LED + buzzer + LCD → alert to user.
- State that the six-window bus layout is the expanded software scenario and the poster photograph represents the physical prototype.

### 5. Run three test scenarios (60 seconds)
Open **Validation Lab**:

1. **Safe Range:** 65 cm, threshold 30 cm, duration 650 ms. Expected: no alert.
2. **Brief Event:** 14 cm, threshold 30 cm, duration 120 ms. Expected: transient condition filtered; LED and buzzer remain off.
3. **Sustained Object:** 14 cm, threshold 30 cm, duration 650 ms. Expected: alert after the 200 ms persistence filter; LED and buzzer show ON and the LCD changes to an alert message.

Explain that these are simulated values for the demonstration, not live sensor measurements.

### 6. Show event records (20 seconds)
Open **Prototype in bus** and use the on-screen + / − buttons or zoom slider. Click a sensor, controller, LCD, LED, buzzer or wiring route; the floating one-line information card identifies the selected part.

Open **Event Archive**, show the recorded test outcomes, and export CSV if requested.

## One-sentence explanation of the software contribution

"The IT component converts the hardware concept into an interactive digital twin: the user can inspect each bus window and sensor, explore the HC-SR04 internals, run repeatable detection scenarios, view output responses, and export the event history."

## Questions to be ready for

**Why are there two round metal cans on the sensor?**
One is the ultrasonic transmitter (T) and the other is the receiver (R). Together with the PCB and connector they form one HC-SR04 module.

**Does this software read the physical sensor?**
No. This version simulates the readings and response logic. It is not yet connected to the Arduino.

**Why does a short event not create an alert?**
The simulator demonstrates a persistence filter. A short event below the configured 200 ms interval is treated as transient; an unsafe condition that persists beyond the interval activates the warning outputs.

**Are all six bus windows already wired in the prototype?**
Do not claim that. The uploaded photographs show two HC-SR04 modules in the physical prototype. Six sensor modules are shown only in the expanded bus-scale software scenario.
