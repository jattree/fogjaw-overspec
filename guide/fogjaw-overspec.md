# FogJaw OverSpec: community firmware

**Summary**: Free firmware that takes the place of Retro Games' own: a shelf for all your games, Spectrum Next games, and a way back to stock. What it is, what you need, and what to do when an NXC game does not appear.

**Sources**: https://github.com/jattree/fogjaw-overspec (its front page, `USB-STICK.md` and the notes of release 2.5-20270108)

**Last updated**: 2026-12-30

---

FogJaw OverSpec is unofficial and non-commercial, and Retro Games has nothing to do with it. Everything else in this guide is about the firmware The Spectrum comes with, unless it says otherwise.

The first release came out on 30 December 2026. The newest as of that day is **2.5-20270108**.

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

**The file's name counts too.** In 2.5-20270108 the machine looks for the name the patch gives, so the right file called `Alien 8.z80` is not found, and the same file called `Alien 8 (1985)(Ultimate Play The Game).z80` is (tried on 30 December 2026 with the programs of that release).

1. On a computer, open the game's folder in `Games/NXC` on the stick.
2. Open the `.nfo` file with a text editor. It lists the name and the MD5 of every file the patch takes.
3. Put one of those files in `Games/Classic`, **named exactly as the `.nfo` has it**.
4. Put the stick back, choose Browse > Check for New Games, then update NXC again.

A game that was split into parts for the shelf, in a folder called `Tape parts`, is not found there either. Put the file itself in `Games/Classic`.

## Something is wrong

[Tell the project](https://github.com/jattree/fogjaw-overspec/issues): what you did, and what you saw.

## Related pages

- [Firmware updates](firmware-updates.md)
- [USB sticks](usb-sticks.md)
- [Loading your own games](loading-your-own-games.md)
- [Controllers and joysticks](controllers-and-joysticks.md)
