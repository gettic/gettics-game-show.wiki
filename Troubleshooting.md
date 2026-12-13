# Troubleshooting

Nothing has run on real hardware yet, so this list is short. If you hit something that isn't here, please
[open an issue](https://github.com/gettic/gettics-game-show/issues).

## Flashing

- **"Failed to connect":** hold the board's **BOOT** button while clicking Connect. Try 115200 baud, another USB
  cable or another socket.
- **No port in the list:** the USB driver is missing, or the cable only charges. Buzzer boards use a CH340 chip. The
  hub radio has a CP2102 or a CH340 chip, and both work. Windows usually installs the drivers by itself. If not,
  get them from the chip makers (WCH and Silicon Labs).
- **The board keeps restarting after flashing:** flash again with "Erase all" switched on. This also erases the
  pairing.
- **Safari or Firefox:** the web flasher only works in Chrome or Edge.

More in the [flashing guide](https://github.com/gettic/gettics-game-show/blob/main/docs/flashing.md#if-something-goes-wrong).

## Buzzers

- **A buzzer doesn't react:** it sleeps after 10 minutes without the hub (5 if it was never paired). Press the big
  button to wake it.
- **A buzzer was flashed again and won't connect:** flashing erases its pairing. Open pairing on the host
  page and pair it again.
- **Which buzzer is which?** Use "blink" in the host page's buzzers list.
- **Is a buzzer too far away?** Use its **Test** button in the host page (see [Signal test](Running-a-Show#signal-test)).
- **A buzzer is plugged into the Pi to charge:** that's fine. The Pi asks each USB port who it is, so a charging
  buzzer is never taken for the hub radio.
- **The hub changed radio channel:** buzzers find the hub again by themselves.

## Hub

- **I can't reach the host page over Wi-Fi:** plug in a LAN cable. The hub is then `gameshow.local`, and its address
  is on the small screen.
- **I forgot the passwords:** the small 2" screen on the hub always shows the Wi-Fi password and the host password.
- **A part doesn't fit the case:** the sizes are settings at the top of each `.scad` file. Sizes marked `GUESS`
  aren't measured on real parts yet.

## Pulling the plug

The hub's system is read-only, so pulling the plug is safe. Still,
[switch it off](Running-a-Show#switching-the-hub-off) first when you can.
