# Saving programs and data to USB

**Summary**: How `SAVE` works on The Spectrum, where the files end up on the USB stick, and how to control which file is written.

**Sources**: [the manual](https://retrogames.biz/support/thespectrum/manuals/), [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/), [James's Kingdom](https://sites.google.com/site/jamesskingdom/Home/computers-exposed/the-spectrum)

**Last updated**: 2026-11-25

---

This page applies to firmware 1.0.1 and later (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 11). Use 1.0.3: version 1.0.1 was withdrawn, 1.0.2 fixed a saving error it introduced, and 1.0.3 improved saving again. See [Firmware updates](firmware-updates.md).

## The short version

With a USB stick plugged in, type `SAVE "test"` in BASIC. The Spectrum creates a tape file called `test_WR.tap` on the stick. The border flashes briefly; saving is much quicker than on real tape. To get it back, attach `test_WR` in Media select and type `LOAD ""` (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 11).

`_WR` marks a tape file as writable. Every file The Spectrum creates has it.

## Which file gets written

The Spectrum decides in this order:

1. **A writable (`_WR`) tape is attached** → everything is saved to it.
2. **You are saving a BASIC program** → a new file named after the program.
3. **You saved a BASIC program earlier** → appended to that same file. This suits a program followed by its data.
4. **A non-writable tape is attached** (a game, say `my-game.tap`) → saved to `my-game_WR.tap`.
5. **None of the above** → `TheSpectrum_WR.tap`.

If the name is taken, a number is added: `test-1_WR`, `test-2_WR` and so on.

(source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 11)

To choose the file yourself, attach the `_WR` tape you want before saving. Rule 1 beats all the others.

## Game saves

Rule 4 means a game that saves high scores or positions through the normal ROM routines writes them to a `_WR` file named after the game, without you swapping tapes (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 11).

**Limit**: programs with their own custom save routines are not captured (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 11). Use a save slot for those. See [Save slots and rewind](save-slots-and-rewind.md).

## When it goes wrong

- **Border turns red**: the save failed, for example because the stick was pulled out (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 11).
- **`SAVE ... CODE` with no stick attached** failed on older firmware; fixed in 1.0.3 (source: [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/)).
- **Keywords in a file name**: allowed from 1.0.3 (source: [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/)).
- Do not switch the machine off while it is saving (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 16).

## Reset machine

Choosing Reset machine in the Classic mode menu ends the current run of saves and finishes writing the tape file (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 10).

## Related pages

- [Classic mode and BASIC](classic-mode-and-basic.md)
- [Cassette tapes and multi-load games](cassette-tapes-and-multiload.md)
- [USB sticks](usb-sticks.md)
