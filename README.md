# Smart Window Protection System — Engineering Digital Twin

A browser-based interactive 3D software simulator for the Smart Window Protection System. It is designed for an academic Design Thinking final review and uses the original prototype photograph cropped from the Project Prototype panel in your submitted poster as the hardware reference.

## What is represented

### From your poster
- Ultrasonic sensor detects an object near the protected window.
- Arduino Uno acts as the controller.
- LED provides a visual warning.
- Buzzer provides an audible warning.
- Character LCD displays normal / alert status.
- Alert is delivered to the user.

### From the prototype photograph inside your poster
- Arduino Uno board
- One HC-SR04 ultrasonic module with its two transducer cans
- Jumper connections
- Character LCD showing an object-detected alert message

### Expanded bus demonstration requested in the conversation
- Six selectable passenger-window zones.
- Exactly one complete HC-SR04 module assigned to each bus window.
- Each HC-SR04 module is modelled as one PCB assembly with a transmitter (T), receiver (R), control electronics and four-pin header. The two metal transducer cans on one HC-SR04 are not two separate sensors.
- The physical prototype bench view shows two sensor modules to match the uploaded photographs. The six-window bus is the expanded software deployment scenario, not a claim that six-window hardware has already been built.

## Features

1. **System Overview** — interactive Three.js bus model, selectable windows, sensor markers, visible detection zones, normal / alert states, LED and buzzer simulation, and LCD emulation.
2. **Sensor Explorer** — enlarged HC-SR04 component model, assembled / exploded view, selectable PCB / TX / RX / control electronics / pin header / ultrasonic-wave details, pinout table, typical technical specifications, and datasheet links.
3. **Prototype Bench** — 3D reconstruction of Arduino Uno, breadboard, two HC-SR04 modules, LCD, LED, buzzer and illustrative jumper wires, plus the original prototype photograph extracted from the poster.
4. **Validation Lab** — configurable distance, unsafe threshold and persistence duration; a live distance ruler with threshold marker and explicit TRIGGERED / NOT TRIGGERED state; preset safe, transient, sustained and threshold-edge scenarios; visual progress; status output.
5. **Event Archive** — per-run records and CSV export.
6. **Responsive interface** — desktop and laptop use, with a simplified narrow-screen layout.

## Run locally

1. Extract the ZIP file.
2. Open this folder in Visual Studio Code.
3. Install the **Live Server** extension if it is not already installed.
4. Right-click `index.html` and select **Open with Live Server**.
5. Keep an internet connection available because Three.js and OrbitControls are imported from jsDelivr using an import map.

A local static server can also be used:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` from this folder.

Do not open the file by double-clicking it if your browser blocks ES module imports under `file://`.

## How to present it

1. Open **System Overview** and rotate the bus.
2. Click W1–W6. Point out that every window has one full HC-SR04 module.
3. Open **Sensor Explorer**. Switch between assembled and exploded views. Select TX, RX, PCB, control circuit and pins to explain their functions.
4. Open **Prototype Bench**. Show the original prototype photograph extracted from the Project Prototype panel of your poster. Explain that the poster defines the signal flow: ultrasonic sensor → Arduino Uno → LED / buzzer / LCD → user alert.
5. Open **Validation Lab**. Run Safe Range, Brief Event (120 ms), and Sustained Object (650 ms). Explain the 200 ms persistence rule as a software demonstration setting.
6. Open **Event Archive** and export CSV if you need a record of the simulation run.

## Important engineering limitations

- This is a **software simulation**, not a live connection to the Arduino Uno or HC-SR04 hardware.
- The distance values, object movement and LED / buzzer states are simulated.
- The 200 ms persistence filter is used as the demonstration decision rule from the project details discussed earlier. It is not printed in the uploaded poster. Confirm the actual firmware rule from your Arduino sketch before claiming it as a measured prototype result.
- The distance threshold in Validation Lab is configurable for demonstration. It is not a validated safety threshold.
- The illustrative circuit wires are not a verified wiring diagram. Exact Arduino pin numbers, LCD interface wiring and buzzer/LED resistor values were not readable from the poster/photos; use your actual `.ino` sketch or circuit drawing to confirm them.
- HC-SR04 is a low-cost educational ranging module, not a certified automotive safety sensor. This demonstration must not be used as a real passenger-safety system.
- Event records exist in the current browser session and can be downloaded as CSV. Refreshing the page resets the session data.

## Included files

- `index.html` — complete application source (HTML, CSS and JavaScript)
- `assets/prototype-from-poster.jpg` — original prototype photograph cropped from the Project Prototype panel of your poster
- `DEMO_GUIDE.md` — final review speaking points and demo sequence
- `TECHNICAL_NOTES.md` — component and algorithm notes

## Datasheet references

- [Arduino-hosted HC-SR04 reference PDF](https://content.arduino.cc/assets/HCSR04.pdf)
- [SparkFun HC-SR04 reference PDF](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf?file=HCSR04.pdf)

Specifications shown in the application are typical module reference values. Check the exact variant supplied with your kit.


## New: Prototype in bus
The new **Prototype in bus** workspace shows the poster hardware physically placed in the 3D bus: HC-SR04 window modules, Arduino Uno controller enclosure, driver LCD, alert LED, buzzer, and illustrative wiring harness. All parts are clickable and open an installation inspector. Use cutaway, wiring, and label toggles to explain the placement.


## Prototype physically installed in the bus
Open the **Prototype in bus** tab in the left navigation. The 3D installation view shows the poster components in their proposed physical positions: one HC-SR04 module per passenger window, an Arduino Uno in the front driver/control bay, one driver-console LCD, one driver alert LED, one buzzer, and visible illustrative wiring routes. Click the 3D components or use the component locator to see location, purpose, and connection information. Toggle cutaway, wiring, and labels. Run a selected-window test to update the bus window, driver outputs, and LCD.

This is a software-scale six-window deployment view; the submitted physical prototype photos show the bench arrangement with two HC-SR04 modules. The wiring colours are illustrative and are not a verified pin-by-pin wiring map.


## Runtime hotfix (blank 3D scene)
The HC-SR04 model stores only JSON-serializable metadata in `userData`. It does not store parent Object3D references there. Three.js `Object3D.clone(true)` serializes `userData` while copying the bus; parent references create a circular structure and throw `Converting circular structure to JSON`, which prevents the 3D scene from initializing.


## Latest review improvements
- Validation Lab has a live distance ruler with the threshold marker and explicit trigger state.
- Prototype Bench shows the original prototype photograph extracted from the poster's Project Prototype panel.
- Bus installation uses enlarged, labelled HC-SR04 module models and stronger component highlights.
- Installation view includes + / - / Fit Bus and a zoom slider.
- Component clicks update a floating one-line explanation.
