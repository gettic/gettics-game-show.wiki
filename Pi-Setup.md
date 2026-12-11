# Pi setup

The hub runs from two ready-made images. Both are in each release:

| File | Goes onto |
|---|---|
| `gameshow-ssd-<version>.img.xz` | The hub's SSD |
| `gameshow-startcard-<version>.img.xz` | The hub's micro SD card (the start card) |

## Steps

1. Download both files from the [latest release](https://github.com/gettic/gettics-game-show/releases/latest).
   Take both from the **same release**, because they belong together.
2. Write each one with [Raspberry Pi Imager](https://www.raspberrypi.com/software/): choose "Use custom" and pick
   the file.
3. For the spare start card, write the start card file again onto a second card.
4. Put the cards and the SSD in the hub and switch it on.

The first start makes the hub's Wi-Fi name, Wi-Fi password and host password at random. The small 2" screen shows
all three, plus the host page address. Now go to [Running a show](Running-a-Show).

## Good to know

- The Pi starts from the SD card, which hands over to the system on the SSD.
- The system is read-only, so pulling the plug is safe. Still, [switch it off](Running-a-Show#switching-the-hub-off)
  first when you can.
- Quizzes and settings live on their own part of the SSD.
- What's in the images and how they're built:
  [IMAGE.md](https://github.com/gettic/gettics-game-show/blob/main/hub/pi/IMAGE.md)

## By hand (draft)

There is also a [Pi setup by hand](https://github.com/gettic/gettics-game-show/blob/main/docs/pi-setup-manual.md)
guide that puts everything on one microSD card. It's a draft that hasn't been run on a real Pi yet. Use the images
if you can.

The images contain Raspberry Pi OS (Debian) software under its own licences. Its source code is available from the
Raspberry Pi and Debian source archives.
