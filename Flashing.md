# Flashing

Every buzzer board and the hub radio need the firmware once. You do it from your PC's browser, with nothing to
install.

**Full guide:** [Flashing the firmware](https://github.com/gettic/gettics-game-show/blob/main/docs/flashing.md)

## The short version

1. Get the file from the [latest release](https://github.com/gettic/gettics-game-show/releases/latest):

   | Board | File | Address |
   |---|---|---|
   | Buzzer | `buzzer-<version>-factory.bin` | 0x0 |
   | Hub radio | `hub-radio-<version>.bin` | 0x0 |
   | Hub radio with an external antenna (ESP32-WROOM-32U board) | `hub-radio-ext-<version>.bin` | 0x0 |

2. Plug in the board with a micro-USB **data** cable. Switch a buzzer on.
3. Open Espressif's web flasher, **https://espressif.github.io/esptool-js/**, in **Chrome or Edge**.
4. Click **Connect** and pick the port: **USB-SERIAL CH340** (buzzer), **CP210x**, **CH340** or **CH9102** (hub radio, depending on the board).
5. Type **0x0** as the address, choose the `.bin` file and click **Program**.
6. Wait for 100 %, then unplug and plug back in.

Flash the board **before** it goes into the case: the USB socket is easier to reach.

Flashing at 0x0 erases the saved settings, so a buzzer has to be paired again afterwards. You pair it from the host
page.

Stuck? See [Troubleshooting](Troubleshooting#flashing).

Next: [Wiring](Wiring)
