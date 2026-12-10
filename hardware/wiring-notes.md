# Wiring Notes

Document the **actual** wiring used in your build. Do not rely on this file as a wiring diagram.

| Board / module | Pin | Connected to | Notes |
|---|---|---|---|
| IR sensor | | Arduino | Record signal, power, and ground connections |
| ESP32-CAM | | | Record communication method and power requirements |
| Motor driver | | Arduino | If included |
| Servo | | Controller | If included |

## Electrical Checks
- Confirm the voltage and current requirements for each module from its datasheet.
- Use a suitable regulated supply for the ESP32-CAM and motors.
- Ensure the system has a common ground where required by the circuit design.
- Avoid powering motors directly from a microcontroller I/O pin.
- Check all connections before switching on.
