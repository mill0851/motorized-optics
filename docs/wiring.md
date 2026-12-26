# Wiring

The same circuit runs either mount: one NodeMCU V2, one TB6612FNG driver and two N20 motors with encoders.

![Wiring schematic](images/wiring-schematic.svg)

## Parts

| Part | Qty | Notes |
|---|---|---|
| NodeMCU V2 (ESP8266MOD) | 1 | The narrow board, which leaves free holes on a breadboard |
| TB6612FNG motor driver board | 1 | SparkFun pin order |
| Motor supply, 2 A or more | 1 | 5 or 6 V for 6 V motors, 12 V for 12 V motors |
| Capacitor, 100 µF, 25 V or more | 1 | Across the motor supply |
| Breadboard with 30 rows or more, jumper wires | 1 | |
| Resistor, 1 kΩ, and capacitor, 100 nF | 1 each | Only for the optional analog signal |

## Check before you switch on

- **Motor supply + goes to VM, never to VCC.** They are next to each other. VCC is the 3.3 V side, and motor voltage there can destroy the driver and the NodeMCU.
- **Go by the letters on the motor board, not the wire colors.** Makers use different colors, and some swap encoder power and ground. A and B may be printed C1 and C2.
- **The analog signal must stay between 0 and 3.3 V.** Measure it with a multimeter first.
- **All grounds are joined:** NodeMCU, driver, motor supply, encoders and signal.

## Breadboard layout

Holes are named by column and row, so a4 is column a, row 4. The driver goes in rows 1 to 8 with its chip side up (VM in d1). The NodeMCU goes in rows 16 to 30 with A0 in b16 and its USB socket at the end of the board.

<img src="images/wiring-breadboard.svg" width="640" alt="Breadboard layout with every wire labelled by its hole">

## Pins

| NodeMCU | Goes to |
|---|---|
| D1, D5 | Motor 1 encoder A, B |
| D6, D7 | Motor 2 encoder A, B |
| D4, D8 | Driver AIN1, AIN2 (motor 1) |
| D3, D0 | Driver BIN1, BIN2 (motor 2) |
| D2 | Driver STBY |
| A0 | Analog signal through 1 kΩ, with 100 nF to ground |
| 3V3 | Driver VCC, PWMA and PWMB, and VCC of both encoders |

All nine usable digital pins are taken. D3, D4 and D8 must be at fixed levels while the board starts, and D0 cannot count encoder pulses, so those four only go to the driver. D2 stays low while the board starts, which keeps the driver off, so the motors do not twitch.

Next: [software setup](software.md). The project's own code is still in development and will be added later.
