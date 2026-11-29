# Technical Notes

## HC-SR04 module operation

1. The controller sends a trigger pulse to TRIG.
2. The module transmits an ultrasonic burst (typically 40 kHz).
3. The receiver detects the reflected sound from a target.
4. The module produces an ECHO pulse whose high duration represents the round-trip time.
5. The controller calculates the distance.

Typical formula:

`distance_cm = echo_time_microseconds × 0.0343 / 2`

The factor of 2 accounts for the sound travelling to the target and returning.

## HC-SR04 module pins

| Pin | Direction | Purpose |
|---|---|---|
| VCC | Power input | +5 V supply |
| TRIG | Input | Trigger pulse from controller |
| ECHO | Output | Pulse-width echo signal to controller |
| GND | Power return | Common ground |

## Typical module reference values

| Parameter | Typical reference |
|---|---:|
| Supply | 5 V DC |
| Current | ~15 mA |
| Carrier | 40 kHz |
| Range | 2–400 cm |
| Trigger pulse | 10 µs minimum |
| Measuring angle | ~15° |

Actual range depends on target geometry, target material, angle, environmental conditions and the HC-SR04 module variant.

## Prototype architecture from the poster

`HC-SR04 → Arduino Uno → LED / Buzzer / LCD → Alert to user`

The poster identifies the components and signal flow but does not provide a full pin-to-pin wiring table. Numeric pin assignments are therefore intentionally not invented in this software package.

## Software persistence rule

For the validation demonstration:

```text
if distance_cm <= configured_threshold:
    start / continue unsafe-condition timer
    if unsafe_condition_duration > 200 ms:
        LED = ON
        BUZZER = ON
        LCD = ALERT MESSAGE
else:
    clear unsafe-condition timer
    LED = OFF
    BUZZER = OFF
    LCD = NORMAL MESSAGE
```

The 200 ms duration is presented as the software demonstration rule based on earlier project details in this conversation. The supplied poster itself does not state this value. Verify it against the physical prototype firmware before presenting it as a measured implementation fact.

## Physical prototype vs expanded software scenario

- Poster: ultrasonic sensor, Arduino Uno, LED, buzzer, LCD.
- Uploaded photos: Arduino Uno, breadboard, jumper wires, two HC-SR04 modules, character LCD.
- Software bus: six windows, one complete HC-SR04 module per window, with an Arduino/controller block and output indicators represented as a proposed expansion.

Do not describe the six-window software layout as the exact photographed physical prototype.


## Review UI updates
- Validation Lab distance meter compares the selected distance with the configurable threshold and displays `TRIGGERED` / `NOT TRIGGERED`. This does not represent the electrical TRIG pin pulse; it indicates the simulated object-distance condition.
- Prototype Bench photo is cropped from the original poster's Project Prototype panel.
- Bus installation displays full HC-SR04 board assemblies at each window, plus on-screen camera zoom and a component click summary.
