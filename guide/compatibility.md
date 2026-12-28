# Compatibility

**Summary**: Known reasons a program loaded from USB fails or misbehaves on The Spectrum, each with the fix to try.

**Sources**: [Retro Games, using custom ROMs](https://retrogames.biz/support/thespectrum/using-custom-roms/), [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/), [the manual](https://retrogames.biz/support/thespectrum/manuals/), [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html), [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), [Video Games Chronicle](https://www.videogameschronicle.com/review/the-spectrum/), [The Register](https://www.theregister.com/2025/12/01/the_spectrum/)

**Last updated**: 2026-11-25

---

The Register's summary is fair: "not 100 percent compatible, but it's very close" (source: [The Register](https://www.theregister.com/2025/12/01/the_spectrum/)). Retro Games does not help with third-party programs and points owners to community forums (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 15).

## Work through these in order

### 1. Update the firmware

Version 1.0.3 added support for games and demos that switch memory pages or palettes on every scanline, improved undocumented Z80 behaviour, and fixed joystick detection for USB programs (source: [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/)). See [Firmware updates](firmware-updates.md).

### 2. Set the right model

A 128K game run as a 48K will fail or lose its music. Press SPACE on the file and change the model; try Universal first (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 8). See [Machine models](machine-models.md).

### 3. Try the original ROMs

The built-in ROM is not Sinclair's. Programs that depend on the original can fail or glitch (source: [Retro Games, using custom ROMs](https://retrogames.biz/support/thespectrum/using-custom-roms/)). See [Custom system ROMs](custom-roms.md).

### 4. Try a different file of the same game

- A snapshot of Bruce Lee that runs in the Fuse emulator crashed every time on The Spectrum, with either ROM. The fix was another snapshot or a TAP file (source: [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html)).
- Video Games Chronicle called `.tzx` support "still shaky" at launch, on the original firmware (source: [Video Games Chronicle](https://www.videogameschronicle.com/review/the-spectrum/)). Whether 1.0.3 changed that has not been checked by us.

So if a `.z80` fails, try the `.tap`; if the `.tzx` fails, try the `.tap` or a different dump.

## Specific symptoms

| Symptom | Cause | Fix |
| --- | --- | --- |
| Flicker in games that use timing tricks for extra colour (Manic Pietro) | Built-in ROM | Original ROMs (source: [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html)) |
| Ultimate Play the Game titles misbehave | Built-in ROM | Original 48K ROM (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §comments) |
| Colours look "strange and messy" in a modern game | Game made with Arcade Game Designer, ULAplus on, no palette supplied | Turn off extended colours for that game (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 8) |
| Joystick dead in a USB game | Old firmware | Update to 1.0.3 (source: [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/)) |
| Second joystick does nothing | Two joysticks only exist on Sinclair Interface 2 | Set type to Sinclair IF 2, or map pad 2 to keys. See [Controllers and joysticks](controllers-and-joysticks.md). |
| Game's own save does not reach the USB stick | Game uses a custom save routine | None; use a save slot instead (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 11) |
| Game is slower than you remember, or too slow | Speed is fixed at 3.5 MHz | None (source: [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html)) |

## Things it will not run

- Disk releases (+3 `.dsk`, TR-DOS `.trd`). No disk formats are supported. See [Loading your own games](loading-your-own-games.md).
- Software needing more than 128K or Pentagon timing (source: [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html)).
- ZX Spectrum Next software. A reader asked and got no answer (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §comments); Next files are not among the supported types, and the Next is a different machine.

## Machine code and POKEs

Readers asked whether machine code and POKEs work, since the processor inside is not a Z80. They do: the emulator reproduces the Z80, and almost every commercial game is machine code (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §comments). The manual describes no built-in cheat or POKE menu; entering POKEs by hand means loading without auto-run in [Classic mode and BASIC](classic-mode-and-basic.md). That route is our suggestion and has not been tested on a unit.

## Built-in games

The 48 carousel games had their original save-to-tape functions removed; the four save slots replace them (source: [The Register](https://www.theregister.com/2025/12/01/the_spectrum/)).

## Related pages

- [Custom system ROMs](custom-roms.md)
- [Machine models](machine-models.md)
- [Loading your own games](loading-your-own-games.md)
- [Troubleshooting](troubleshooting.md)
