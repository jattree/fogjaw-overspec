# FogJaw OverSpec: community firmware

**Summary**: Free firmware that takes the place of Retro Games' own: a shelf for all your games, Spectrum Next games, and a way back to stock. What it is, what you need, and what to do when an NXC game does not appear.

**Sources**: https://github.com/jattree/fogjaw-overspec (its front page, `USB-STICK.md` and the notes of releases 2.5-20270108 to 2.5-20270110); 8BitDo's manual for its USB Adapter, https://support.8bitdo.com/Manual/USB_Adapter/ps4_switch.html

**Last updated**: 2026-12-31

---

FogJaw OverSpec is unofficial and non-commercial, and Retro Games has nothing to do with it. Everything else in this guide is about the firmware The Spectrum comes with, unless it says otherwise.

The first release came out on 30 December 2026. The newest as of 31 December is **2.5-20270110**.

## What it adds

- A shelf of cassettes with your own games from a USB stick, with search and favourites.
- Spectrum Next games, and NXC games: colour versions of classics, built on the machine from your own copy.
- Save, load and rewind from a pause menu, widescreen, a CRT look, and 50 or 60 Hz.
- Wi-Fi, wired network and Bluetooth controllers, through USB adapters.
- Updates over the internet or from a USB stick.

(source: https://github.com/jattree/fogjaw-overspec)

## What you need to install it

- A computer with Windows, macOS or Linux.
- A USB-A to USB-A cable that carries data.
- A screwdriver. The case comes off once, to reach the FEL button on the main board. Nothing is soldered.
- About 650 MB free on the computer, for the backup.

The installer backs up your machine's own firmware first. **Keep that backup:** it is made from your machine, for your machine, and it is the way back.

It replaces the console's own firmware, at your own risk. [How to install it](https://github.com/jattree/fogjaw-overspec#installing-it).

## Going back to stock

With the installer and the cable, or on the console: System > Restore Original Firmware, with the backup's three files in `THESPECTRUM/Stock Backup` on a USB stick.

Retro Games' own updates cannot go back to an older version. See [Firmware updates](firmware-updates.md).

## Keeping it up to date

- **With internet:** System > Software Updates > Check for Online Update.
- **Without:** put `fogjaw-2.5.fwu` in `THESPECTRUM/Updates` on the stick, then choose Update FogJaw from USB.

## An NXC game does not appear, and I have the game

Update NXC counts it as "without its game". An NXC patch changes a game byte by byte, so it takes only the exact files it was made for. The same game from another tape, or the same tape in another format, is a different file. An original `.tzx` with a loader of its own is often not one of them, where a `.tap` of the same game is.

**From 2.5-20270109 on, the file's name does not matter.** The machine knows a game by what is in the file, anywhere under `Games` except `Games/Next`. What still waits is listed on the stick in `Games/NXC/WAITING.txt`, with the files each game can be made from: name, length and MD5.

1. On a computer, open `Games/NXC/WAITING.txt` on the stick.
2. Put one of the files listed for your game in `Games/Classic`, under any name.
3. Put the stick back and update NXC again.

**In 2.5-20270108 and before, the name counts too.** The right file called `Alien 8.z80` is not found, and the same file called `Alien 8 (1985)(Ultimate Play The Game).z80` is. Update FogJaw first, or give the file the exact name that the `.nfo` in the game's folder in `Games/NXC` has for it, put it in `Games/Classic`, and choose Browse > Check for New Games before you update NXC.

## An 8BitDo USB adapter: the pad connects and does nothing

8BitDo's USB adapter does the Bluetooth part itself and looks like a wired controller to The Spectrum. So it is normal that Settings > Bluetooth does not list it: that page is for ordinary Bluetooth dongles.

In its Switch and Mac modes the adapter can say that it is a Nintendo or Sony controller. **Up to 2.5-20270109** FogJaw then gave it that maker's driver, which it does not answer, and the pad stopped after a few seconds. **From 2.5-20270110 on** it goes back to the plain driver by itself: after each start of the machine the pad can pause for about ten seconds the first time.

Without the update, use X-input mode: with the controller connected, hold **Select + Up** for 3 seconds, until the adapter's light blinks twice. Select is Share on a PS4 pad and Create on a PS5 one (source: 8BitDo's manual, above).

## Something is wrong

[Tell the project](https://github.com/jattree/fogjaw-overspec/issues): what you did, and what you saw.

## Related pages

- [Firmware updates](firmware-updates.md)
- [USB sticks](usb-sticks.md)
- [Loading your own games](loading-your-own-games.md)
- [Controllers and joysticks](controllers-and-joysticks.md)
