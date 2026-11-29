# Prototype-in-Bus Installation View

This project keeps the original Smart_Window_Engineering_Simulator as its base and adds a dedicated **Prototype in bus** page. The page visually places the poster prototype components in the bus model and makes them clickable.

## What is physically drawn in the bus model
- One complete HC-SR04 module above each of the six passenger windows (software-scale deployment). One module contains both TX and RX transducers on one PCB.
- One Arduino Uno board inside a transparent controller enclosure in the front/driver control bay.
- One 16×2 LCD on the driver console.
- One driver alert LED beside the display.
- One buzzer beside the driver console.
- Coloured illustrative harness branches from the sensors to the controller, and output branches from the controller to the LED, buzzer and LCD.

## Click interactions
- Click a window or sensor on the bus to inspect the corresponding US-W1 to US-W6 module.
- Click Arduino Uno, LCD, LED, buzzer, or the harness to inspect its installed location, purpose, and connection role.
- The inspector offers a link to the full HC-SR04 Sensor Explorer and a button to run a window test.
- Cutaway, wiring, and labels can be toggled independently.
- A simulated alert updates the matching window, driver LED, buzzer and LCD display.

## Important truthfulness note
The uploaded poster shows the conceptual chain **Ultrasonic Sensor → Arduino Uno → LED / Buzzer / LCD**. The uploaded prototype photographs show a bench build with Arduino, two complete HC-SR04 modules, jumper wiring, and LCD. The six-window bus view is a proposed scale-up of this concept, not evidence that six sensors have already been installed in a real bus. The shown cable routes are illustrative; they are not a verified pin-by-pin wiring diagram.
