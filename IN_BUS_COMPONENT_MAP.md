# Prototype Component Placement in the Bus

| Prototype component | Modelled installation location | Clickable behaviour |
|---|---|---|
| HC-SR04 modules | Above the passenger-window openings, one complete module per monitored window | Selects US-W1 to US-W6 and exposes the Sensor Explorer action |
| Arduino Uno | Transparent enclosure in the forward driver/control bay | Opens controller location, purpose and interface role |
| 16×2 LCD | Driver console, facing the operator | Opens display explanation; screen text mirrors simulator status |
| Alert LED | On the driver console beside the LCD | Opens visual alert output detail; turns red in alert state |
| Buzzer | On the driver console beside the display | Opens audible alert output detail; alert state is reflected in the inspector |
| Wiring harness | Illustrative interior side / belt-line cable route | Opens harness route and connection explanation |

## Interaction steps
1. Navigate to **Prototype in bus**.
2. Use **Cutaway ON** to see inside the bus shell.
3. Click a blue US-W sensor ring or the window glass.
4. Click Arduino Uno, LCD, Alert LED, Buzzer or the wire route to inspect them.
5. Turn wiring and labels on/off to isolate parts.
6. Run **Demonstrate selected window**. The matching window highlight, driver LED, buzzer and LCD state update through the same simulated state.

## Source distinction
The poster's conceptual architecture is Ultrasonic Sensor → Arduino Uno → LED / Buzzer / LCD. The actual uploaded photographs show the bench prototype with Arduino Uno, two HC-SR04 modules, jumper wires and a 16×2 LCD. The six-window bus installation is an illustrative software scale-up, not a claim that six modules have been installed and verified in a real bus.
