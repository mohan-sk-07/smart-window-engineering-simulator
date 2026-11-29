# Update notes

This edition adds the requested review improvements to the fixed Smart Window Engineering Simulator:

1. **Validation Lab distance bar** — displays the simulated measured distance, the configured unsafe threshold, and a live `TRIGGERED` / `NOT TRIGGERED` state. The sensor threshold state is separate from the 200 ms persistence decision.
2. **Poster prototype image** — the Prototype Bench now uses the photograph cropped from the `PROJECT PROTOTYPE` panel in the original poster PDF. It no longer substitutes the three separately uploaded prototype images in this panel.
3. **Clearer bus installation parts** — each window has an enlarged HC-SR04 board model with two transducer cans, a mount, a bright locating ring, a beam illustration and a readable US-W1...US-W6 label. Arduino enclosure, LCD, LED and buzzer visibility were increased.
4. **Easier zoom** — on-screen + / - buttons, zoom slider and Fit Bus button supplement mouse-wheel zoom. Selecting a component automatically focuses it.
5. **One-line visual info** — clicking an installed component updates the floating information card over the 3D bus as well as the inspector panel.

All sensor distance values and state changes remain simulated until a compatible live controller feed is connected. The bus-scale installation remains a proposed six-window software model; the poster photo shows the physical prototype arrangement.
