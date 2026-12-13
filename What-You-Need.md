# What you need

You need **one hub** and as many **buzzers** as you like. The full list, with what to look for and example shops
and prices, is in the **[parts list](https://github.com/gettic/gettics-game-show/blob/main/hardware/PARTS.md)**.

## For each buzzer

- An ESP32 board with an 18650 battery holder (ESP32-WROOM-32, charger, on/off switch, micro-USB with a CH340 chip)
- One flat-top 18650 Li-ion cell, 3000 mAh or more, from a known brand
- A 30 mm transparent arcade button and four 6x6 mm tactile switches (7 mm tall)
- 6 pre-wired WS2812B LEDs (10 mm), cut from a string
- Two 100 kOhm resistors, Dupont jumper wires, spade connectors, heat shrink and a few M3 screws
- PLA filament, plus a little clear or natural PLA for the glow band and key caps

## For the hub

- A Raspberry Pi 3 Model B (or 3B+)
- A 2.5" SATA SSD (7 mm thick, 120 GB or more) and a short USB-to-SATA cable
- Two microSD cards, 8 GB or more (one in the Pi, one spare)
- An ESP32 board with an ESP32-WROOM-32U module (external antenna socket, CP2102 or CH340 USB chip) as the hub
  radio, with a short micro-USB cable
- A 2.4 GHz flexible sticker antenna with a u.FL plug, for the hub radio
- A 2" ST7789 screen (240x320), like the Waveshare "2inch LCD Module"
- A USB-C panel socket, a rocker switch, a micro-USB plug with screw terminals and two 90-degree USB-A adapters
- A 5 V 3 A USB-C power supply and an HDMI cable to the stage screen

## Tools

- A 3D printer (every part fits a small bed)
- A small Phillips screwdriver and a hex key for your M3 screws
- A soldering iron for the few wire joints, side cutters, and a lighter or heat gun for the heat shrink
- A PC with Chrome or Edge for flashing

## Safety

18650 cells hold a lot of energy. Never short them, never use a dented cell, charge only in the buzzer (its board
has the charger), and don't leave charging buzzers alone.

Sizes marked GUESS in the parts list aren't confirmed on real parts yet.

Next: [Printing](Printing)
