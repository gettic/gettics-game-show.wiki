# Wiring

**Full guide, with every step:** [Wiring](https://github.com/gettic/gettics-game-show/blob/main/docs/wiring.md)

## Buzzer

![Buzzer wiring](https://raw.githubusercontent.com/gettic/gettics-game-show/main/docs/img/wiring_buzzer.png)

| What | Board pin |
|---|---|
| Main button | GPIO27 |
| A / B / C / D keys | GPIO25 / GPIO26 / GPIO32 / GPIO33 |
| LED data | GPIO23 |
| LED power | 3V3 and GND |
| Battery level | GPIO34 (middle of two 100k resistors) |

- The buttons all go to GND on their other side. That's plugs only, no soldering.
- The LEDs are one string of 6: main button, glow band, then A, B, C, D.
- The soldering is the LED string's 3 wires and the battery-level divider: about 5 joints.
- The pin order in the diagram isn't the order on your board, so look for the names printed next to the pins.

## Hub

![Hub wiring](https://raw.githubusercontent.com/gettic/gettics-game-show/main/docs/img/wiring_hub.png)

- **Screen:** 8 Dupont wires to the Pi's header. VCC goes to pin 1 (3V3), **never 5V**.
- **USB:** the SSD cable and the hub radio go into the Pi's inner USB pair (farthest from the LAN socket).
- **Power:** USB-C socket + goes through the rocker switch to the micro-USB plug +, and GND goes straight to GND.
  Check + and - twice before plugging in.

Next: [Build a buzzer](Build-a-Buzzer)
