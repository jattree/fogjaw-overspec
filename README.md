# FogJaw Spectrum

[![Support JonOverDoesIt on Ko-fi](https://img.shields.io/badge/Support%20JonOverDoesIt-Ko--fi-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/jonoverdoesit)

**Your whole Spectrum collection, and Spectrum Next games, on your TV, on The Spectrum.**

FogJaw Spectrum is free community firmware for Retro Games Ltd's The Spectrum, the rubber-key one. Put your games on a USB stick, plug it in, and browse
them like a shelf of cassettes. Pick one and play.

<img src="images/shelf.png" width="720" alt="The shelf: a row of cassette spines, with the cover, details and screen of the darts game 180 above them">

- **Play your own games,** not just the 48 that came with it: tapes, snapshots and disks.
- **Play Spectrum Next games.** The machine as it is sold cannot.
- **Rewind** when it goes wrong, save anywhere, and use cheats and POKEs.
- **Bring a controller:** wired, or Bluetooth with a dongle.
- **Change your mind.** You can put the stock firmware back.

> **Unofficial community project.** Independent and non-commercial. **Not affiliated with, endorsed by, or supported by Retro Games Ltd, Sky UK Limited,
> Amstrad, Sinclair Research, or SpecNext Ltd.** A modified unit is supported by the community, not by Retro Games. No Retro Games programs, official firmware
> images, NextZXOS, or commercial games are distributed here.

**Have a The Spectrum with its own firmware, and stuck?** The [owner's guide](guide/README.md) is for you: set-up, USB sticks, controllers, games that will not load.

## Where it stands (December 2026)

**In development. There is no release to download yet.** FogJaw Spectrum is installed and running on our own test unit. The firmware and an installer for
Windows, Mac and Linux will be on this page's [Releases](https://github.com/jattree/thespectrum/releases) when they are ready.

It is the sister of [OverBerry](https://github.com/jattree/overberry), for THE A1200. Its Spectrum and Next emulator is [OverSpec](https://github.com/jattree/overspec), which also runs on Windows, Mac and Linux.

## Everything it does

### Your games

- **Classic Spectrum:** 48K, 128K, +2, +2A, +3, Pentagon and Timex, from `.tap`, `.tzx`, `.pzx`, `.sna`, `.z80`, `.szx`, `.dsk`, `.trd`, `.scl`, `.mdr`, `.rom` and more. TR-DOS disks need
  your own copy of its ROM.
- **Games on several tapes** play as one, from an `.m3u` playlist, and the pause menu winds to any of them.
- **Spectrum Next:** `.nex` games, with their data files beside them.
- **NextBASIC programs, and tapes and snapshots for the Next,** started by NextZXOS, the Next's own system. You need your own copy of it.
- **NXC and NexClash patches:** colour versions of games you own, built on the machine from your own copy.
- **No games are included.**

### The shelf

- **Four shelves:** Classic, the Top 500, Next and NXC.
- **Six looks,** from a plain rack to Cinema Glass, a cover wall and a magazine.
- **Covers, screens, maps and instructions,** where your stick has them.
- **New games join by themselves** when you plug the stick in. Moved a file? Its artwork, saves and place in your favourites go with it.
- **Search, favourites, recently played,** and more by the same publisher, in the same style or from the same year.
- **A museum mode** that plays through your collection by itself.
- **Free homebrew games** to download from their authors, and em00k's GetIt library for the Next.
- **In English, Spanish and Russian.**

### While you play

<img src="images/pause-menu.png" width="560" alt="The pause menu over Cut the Rope: Resume game, Save state, Load state, Rewind gameplay, Cheats and POKEs, Performance overlay, Frame skip, Return to Carousel">

- **Save, load and rewind** from the pause menu.
- **50 or 60 Hz.** At 50 Hz the picture keeps in step with the TV.
- **Overscan and a test card,** for a TV that cuts the edges off.
- **Keys on a pad:** choose which keys each game's buttons press.
- **A performance overlay** shows how hard the machine is working.

### The system

- **Wi-Fi, wired network and Bluetooth controllers,** through USB adapters. The list is below.
- **Signed updates** from a USB stick, which leave the previous version in place.
- **Send a game to it from your phone** or computer, on your own network.
- **SSH,** and a debugger for people who write Next programs (DeZog).

## What runs

**[The lists](COMPATIBILITY.md):** every Next game we have timed on a real The Spectrum, and the 42,427 classic files the emulator was tried on.

## What you need to install it

There will be an installer for Windows, Mac and Linux. This is what to have ready.

- **A USB-A to USB-A cable** (a normal USB plug on both ends) that carries data.
- **A computer** running Windows, macOS or Linux.
- **A screwdriver.** The case has to come off once, to reach a small button on the main board. There is nothing to solder.
- **A USB stick** for your games, FAT32 or exFAT.
- **Room for a backup** of your unit's own firmware, about 300 MB. This is made first. Keep it safe: it is what puts your unit back to stock.

You need the computer and the cable **once**. After that, updates go on from a USB stick.

### Going back to stock

You can put the stock firmware back at any time from the backup of your unit.

## Known issues

- A few of the heaviest Next games drop below full speed in places. [The list](COMPATIBILITY-NEXT.md) has every figure.
- Some titles that NextZXOS starts run below full speed, Atic Atac Remake most of all.
- Next programs that need the Next's Raspberry Pi or its own Wi-Fi do not get past asking for it, NEXT Glider among them.

## For the technically minded

<details>
<summary><b>What is different from the stock firmware</b></summary>

| | Stock | FogJaw Spectrum |
|---|---|---|
| Emulator | Retro Games' own | OverSpec |
| Spectrum Next games | No | Yes |
| Disks | No | +3, TR-DOS and Microdrive |
| Linux | 3.4 | 6.12 |
| Network | No | USB Wi-Fi and Ethernet adapters |
| Bluetooth controllers | No | With a USB Bluetooth dongle |
| Updates | Signed by Retro Games, no going back to an older version | Signed by us; the previous version stays on the unit |
| Processor speed | | 1.0 GHz, or 1.2 GHz if you choose it |
| Games included | 48 | None |

</details>

<details>
<summary><b>USB adapters: what the drivers are for</b></summary>

Wi-Fi with a Realtek RTL8188EU adapter is in daily use on our own unit. **The others have been tried in an emulated unit only,** and many of the same ones are in daily use with
[OverBerry](https://github.com/jattree/overberry).

- **Wi-Fi 6:** adapters with AIC's AIC8800D80 (UGREEN AX900), which needs its maker's own files on your stick once
- **Wi-Fi 5 and 4:** Realtek, MediaTek, Ralink and Atheros adapters
- **Wired network:** adapters with ASIX, Realtek RTL8152/8153/8156 or SMSC chips, and an iPhone's or Android phone's connection by cable
- **Bluetooth:** CSR8510, Broadcom BCM20702, Barrot, Realtek RTL8761BU and Realtek RTL8821CU, which has Wi-Fi in the same dongle
- **Controllers:** wired Xbox, PlayStation, Nintendo and Logitech pads

Dongles are sold with different chips under one model name. Go by the chip or the USB ID, not the name on the box.

</details>

## Thanks

Alberto Conde for emuspec256, Dean Woodyatt for NexClash, em00k for GetIt, Garry Lancaster for NextZXOS, and everybody who writes games for the Next. The Sinclair ROMs are © Amstrad, who allow their use with emulators.
