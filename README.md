# FogJaw OverSpec

[![Support JonOverDoesIt on Ko-fi](https://img.shields.io/badge/Support%20JonOverDoesIt-Ko--fi-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/jonoverdoesit)

**Your whole Spectrum collection, and Spectrum Next games, on your TV, on The Spectrum.**

FogJaw OverSpec is free community firmware for Retro Games Ltd's The Spectrum, the rubber-key one. Put your games on a USB stick, plug it in, and browse
them like a shelf of cassettes. Pick one and play.

> **This firmware is for The Spectrum, Retro Games Ltd's console of 2024. It is not for a ZX Spectrum Next,** and cannot be installed on one. It lets The Spectrum play Next games, by emulation.
>
> **It is an unofficial community project.** It is not made, endorsed or supported by Retro Games Ltd, by SpecNext Ltd and the ZX Spectrum Next team, or by Sky UK Limited, Amstrad or
> Sinclair Research. Their names are used only to say what it runs on and what it plays. Please do not ask them for help with it: [ask us](https://github.com/jattree/fogjaw-overspec/issues).

<img src="images/shelf.png" width="720" alt="The shelf in its look Cinema Glass: covers in a row, and behind them Cabal, playing by itself">

- **Play your own games,** not just the 48 that came with it: tapes, snapshots and disks.
- **Play Spectrum Next games.** The machine as it is sold cannot.
- **Rewind** when it goes wrong, save anywhere, and use cheats and POKEs.
- **Bring a controller:** wired, or Bluetooth with a dongle.
- **Change your mind.** You can put the stock firmware back.

It is free and non-commercial. No Retro Games programs, official firmware images, NextZXOS, or commercial games are distributed here.

**Have a The Spectrum with its own firmware, and stuck?** The [owner's guide](guide/README.md) is for you: set-up, USB sticks, controllers, games that will not load.

## Download

**[The newest release](https://github.com/jattree/fogjaw-overspec/releases/latest)** has the firmware and the installer for Windows, Mac and Linux. [How to install it](#installing-it) is below.

It is the sister of [OverBerry](https://github.com/jattree/overberry), for THE A1200. The Spectrum and Next in it is [OverSpec](https://github.com/jattree/overspec), our emulator, which also runs on Windows, Mac and Linux.

## Everything it does

### Your games

- **Classic Spectrum:** 48K, 128K, +2, +2A, +3, Pentagon and Timex, from `.tap`, `.tzx`, `.pzx`, `.sna`, `.z80`, `.szx`, `.dsk`, `.trd`, `.scl`, `.dck` and more. TR-DOS disks need
  your own copy of its ROM, as `THESPECTRUM/ROMs/trdos.rom` on the stick.
- **Games on several tapes** play as one, from an `.m3u` playlist of `.tap` and `.tzx` files, and the pause menu winds to any of them.
- **Spectrum Next:** `.nex` games, with their data files beside them. (A `.nex` over 16 MB is started by NextZXOS.)
- **NextBASIC programs, and tapes and snapshots for the Next,** started by NextZXOS, the Next's own system. [You add your own copy of it.](#adding-nextzxos)
- **NXC and NexClash patches:** colour versions of games you own, built on the machine from your own copy.
- **No games are included.**

### The shelf

- **Four shelves:** Classic, the Top 500, Next and NXC.
- **Six looks:** Cinema Glass, a rack of cassettes, a wall of covers, a plain one, a workbench and a magazine.
- **Covers and screens:** the loading screen out of the game's own file, and **Get Covers** downloads box covers for your games. [How](USB-STICK.md#covers-and-pictures).
- **Maps and instructions,** where your stick has them.
- **New games join by themselves** when you plug the stick in. Moved a file? Its artwork, saves and place in your favourites go with it.
- **Search, favourites, recently played,** and more by the same publisher, in the same style or from the same year.
- **A museum mode** that plays through your collection by itself.
- **Free homebrew games** to download from their authors, and em00k's GetIt library for the Next.
- **In English, Spanish and Russian.**

<img src="images/looks.png" width="720" alt="The same shelf in all six looks">

### While you play

<img src="images/pause-menu.png" width="560" alt="The pause menu over Cut the Rope: Resume game, Save state, Load state, Rewind gameplay, Cheats and POKEs, Performance overlay, Frame skip, Quit to Shelf">

- **Save, load and rewind** from the pause menu.
- **4:3 as it was, or widescreen,** and a CRT look with an old television's lines and round corners.
- **50 or 60 Hz.** At 50 Hz the picture keeps in step with the TV.
- **Overscan and a test card,** for a TV that cuts the edges off.
- **Keys on a pad:** choose which keys your pad presses, for all games at once or for one.
- **A performance overlay** shows how hard the machine is working.

### The system

- **Wi-Fi, wired network and Bluetooth controllers,** through USB adapters. The list is below.
- **Signed updates,** over the internet or from a USB stick. The previous version stays in place.
- **Send a game to it from your phone** or computer, on your own network.
- **SSH,** with a key of your own from the stick, and a debugger for people who write Next programs (DeZog).

## What runs

**[The lists](COMPATIBILITY.md):** every Next game we have timed on a real The Spectrum, and the 42,427 classic files the emulator was tried on.

## Installing it

Have this ready:

- **A USB-A to USB-A cable** (a normal USB plug on both ends) that carries data.
- **A computer** running Windows, macOS or Linux.
- **A screwdriver.** The case has to come off once, to reach the FEL button, a small one on the main board. There is nothing to solder.
- **A USB stick** for your games, FAT32 or exFAT. [What goes where on it](USB-STICK.md).
- **Room for a backup** of your unit's own firmware, about 300 MB, and twice that while it is being made and checked (650 MB). This is made first. Keep it safe: it is what puts your unit back to stock.

Then:

1. Download two files from [the newest release](https://github.com/jattree/fogjaw-overspec/releases/latest): the installer for your computer, and `fogjaw-installer.fjk`, which is what it
   installs. Unpack the installer, and put `fogjaw-installer.fjk` beside it.
2. Start the installer. It shows a picture of every step: opening the case, the FEL button, the socket, and what the console is doing.
   On Windows and Linux it shows **Allow access** once it has found the console: press it, and say Yes to what your computer asks. It goes no further without that.
   If it asks for `fogjaw-installer.fjk`, as it may on a Mac, choose it where you put it.
3. Let it make the backup, and copy the backup's three files (`.img`, `.img.sha256` and `.img.unit`) somewhere safe.
4. Install. Then take the cable out, close the case, and put your games stick in.

**The installer's window does not open on Windows?** Get the newest one: since 0.3.8 it tries another way to draw its window when one does not work with your graphics driver.
If it still does not open, [tell us](https://github.com/jattree/fogjaw-overspec/issues) and add its log: paste `%LOCALAPPDATA%\FogJaw OverSpec Installer` into the File Explorer's
address bar to find `log.txt`.

**This replaces the console's own firmware, at your own risk.** We have installed it on two units of our own, and put the stock firmware back on one of them, but nobody can
promise that nothing goes wrong with yours. If an install is cut off, start it again: the FEL button always works.

You need the computer and the cable **once**. After that, updates come over your network or from a USB stick.

### Going back to stock

You can put the stock firmware back at any time from the backup of your unit: with the installer and the cable, or on the console itself, with System > Restore Original Firmware
and the backup's three files in the folder `THESPECTRUM/Stock Backup` on a USB stick.

### Your games stick

| Folder | What goes in |
|---|---|
| `Games/Classic` | Tapes, snapshots and disks. Folders in it are fine |
| `Games/Next` | Next games, each in a folder of its own with its files |
| `Games/NXC` | [NXC and NexClash patches](#nxc-and-nexclash-patches), and the games built from them |
| `Games/Inbox` | Anything you have not sorted yet: Browse > USB Inbox |
| `THESPECTRUM/ROMs` | `trdos.rom`, for TR-DOS disks |
| `THESPECTRUM/NextZXOS` | Your copy of [NextZXOS](#adding-nextzxos) |
| `THESPECTRUM/Updates` | An update from a stick: `fogjaw-2.5.fwu`, and `nxc-main.zip` for new NXC patches |
| `THESPECTRUM/Stock Backup` | The backup of your unit's own firmware, to go back to it |

**[Your games stick, in full](USB-STICK.md)** has the whole layout: which files play, games on several tapes, pictures for the shelf, and what FogJaw keeps there itself.

## NXC and NexClash patches

These turn Classic games you own into colour versions for the Next. The Spectrum builds them itself, from the games on your stick, and puts them on the NXC shelf.

- **With internet:** System > Software Updates > Update NXC / NexClash Patches. It fetches the patches that are new or changed, and builds the games you have.
- **Without:** on any computer, open [github.com/jattree/nxc](https://github.com/jattree/nxc), choose Code, then Download ZIP. Put `nxc-main.zip` in `THESPECTRUM/Updates` on your
  stick, without unpacking it. Then choose System > Software Updates > Update NXC from USB.
  If your Mac unpacked it for you, right-click the folder, choose Compress, and use that ZIP.

Update NXC from USB also builds patches you copied into `Games/NXC` yourself. Give each a folder of its own, with its `.nxb` beside it if it has one: those are its painted pictures, and "Painted scenery" in the game's menu shows them. A patch whose game is not on your stick waits: add the game, and update again.

**You have the game, and its patch still waits?** A patch takes only the exact files it was made for. Another tape of the game, or the same one as `.tzx` where it wants a `.tap`, is not one of them. `Games/NXC/WAITING.txt` on your stick lists every game that waits, with the files each one can be made from. Put one of those in `Games/Classic`, under any name, and update again. (In 2.5-20270108 and before there is no such list, and the file must have the exact name that the `.nfo` beside the patch gives it.)

## Adding NextZXOS

Classic games and `.nex` games do not need it. NextBASIC programs, and tapes and snapshots for the Next, do, and so does the Next's own menu.

1. Download the newest System/Next distribution from [specnext.com/latestdistro](https://www.specnext.com/latestdistro/). The lightweight version (`sn-lite-…zip`) has all that
   is needed. Unpack it on your computer.
2. Make a folder `NextZXOS` in the folder `THESPECTRUM` on your games stick. Copy `TBBLUE.FW` and the folders `dot`, `machines`, `nextzxos` and `sys` into it.
3. Put the stick in and start a title that needs NextZXOS. It is copied into the console, once, and the title starts. To move to a newer version, put that on the stick in place of the
   old one.

## Next games with a program for the Raspberry Pi

A Spectrum Next can have a Raspberry Pi inside, and some games come with a program for it. The Spectrum runs that program itself, so you need no Pi and no Pi software.
Copy the game's whole folder, as you downloaded it, to `Games/Next` on your stick, and start it from the shelf. Do not run its `Install.bas`.

These run: GTA, NEXT Glider, Balls Panic!, RainSPI and SPITest. GTA and NEXT Glider are about 5% slow at the standard 1.0 GHz, and at full speed with CPU Speed
(System > Advanced) at 1.2 GHz.

## Known issues

- A few of the heaviest Next games drop below full speed in places. [The list](COMPATIBILITY-NEXT.md) has every figure.
- Some titles that NextZXOS starts run below full speed, Atic Atac Remake most of all.
- NextZXOS started by itself cannot save to its card. Titles started from the shelf keep what they save.
- Next programs that need the Next's own Wi-Fi do not get past asking for it. Nor do those that need its Raspberry Pi, but for the five named above.

**Found something else?** This is not perfect, and we can only mend what we know about. [Open an issue](https://github.com/jattree/fogjaw-overspec/issues): say what you did, what
you saw, and the version (System > System Information). Fixes come as updates, over the internet or from a stick.

## For the technically minded

<details>
<summary><b>What is different from the stock firmware</b></summary>

| | Stock | FogJaw OverSpec |
|---|---|---|
| Emulator | Retro Games' own | OverSpec |
| Spectrum Next games | No | Yes |
| Disks | No | +3 and TR-DOS |
| Linux | 3.4 | 6.12 |
| Network | No | USB Wi-Fi and Ethernet adapters |
| Bluetooth controllers | No | With a USB Bluetooth dongle |
| Updates | Signed by Retro Games, no going back to an older version | Signed by us; the previous version stays on the unit |
| Processor speed | | 1.0 GHz, or 1.2 GHz if you choose it |
| Games included | 48 | None |

</details>

<details>
<summary><b>USB adapters: what the drivers are for</b></summary>

Wi-Fi with a Realtek RTL8188EU adapter and a wired network with an ASIX AX88772E one have been used on our own units. **The others have been tried in an emulated unit only,** and many of the same ones are in daily use with
[OverBerry](https://github.com/jattree/overberry).

- **Wi-Fi 6:** adapters with AIC's AIC8800D80 (UGREEN AX900), which needs its maker's own files on your stick once
- **Wi-Fi 5 and 4:** Realtek, MediaTek, Ralink and Atheros adapters
- **Wired network:** adapters with ASIX, Realtek RTL8152/8153/8156 or SMSC chips, and an iPhone's or Android phone's connection by cable
- **Bluetooth:** CSR8510, Broadcom BCM20702 (ASUS USB-BT400 from 2.5-20270111), Barrot, Realtek RTL8761BU and Realtek RTL8821CU, which has Wi-Fi in the same dongle
- **Controllers:** wired Xbox, PlayStation, Nintendo and Logitech pads, and 8BitDo's own USB adapters, which count as a wired pad: the Bluetooth page does not list them. With 2.5-20270109 or before, set the adapter to its X-input mode

Dongles are sold with different chips under one model name. Go by the chip or the USB ID, not the name on the box.

</details>

## Licences

FogJaw OverSpec is given away and not for sale. What others made in it, and under which terms, is in `NOTICES.txt` beside each release and on the unit. The source of the parts under
the GNU licences (Linux, U-Boot, BusyBox, the Next's boot ROM and others), with our changes to them, is beside each release too.

## Thanks

Alberto Conde for emuspec256, Dean Woodyatt for NexClash, em00k for GetIt, Garry Lancaster for NextZXOS, and everybody who writes games for the Next. The Sinclair ROMs are © Amstrad, who allow their use with emulators.
