# Classic mode and BASIC

**Summary**: Classic mode makes The Spectrum behave like an original machine that starts in BASIC; this page covers getting in and out, its menu, and what differs from Carousel mode.

**Sources**: [the manual](https://retrogames.biz/support/thespectrum/manuals/), [James's Kingdom](https://sites.google.com/site/jamesskingdom/Home/computers-exposed/the-spectrum), [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html), [The Register](https://www.theregister.com/2025/12/01/the_spectrum/)

**Last updated**: 2026-11-25

---

## Getting in

From the carousel: **SPACE** → Advanced options → **Switch to classic mode** (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 10).

To start in BASIC every time: Advanced options → **Boot mode**. The change applies from the next power-on (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 6).

You get a copyright line reading "© 2024 Retro Games Ltd" where Sinclair's used to be, then the keyword cursor (source: [James's Kingdom](https://sites.google.com/site/jamesskingdom/Home/computers-exposed/the-spectrum), §Getting started).

## Typing BASIC

Keywords are entered with single key presses exactly as on a real Spectrum, using the legends printed on the keys (source: [The Register](https://www.theregister.com/2025/12/01/the_spectrum/)). One owner found this far easier than on a PC emulator, where keywords need awkward key combinations (source: [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html)).

So magazine listings can be typed in as printed. A USB keyboard also works, with SHIFT as CAPS SHIFT and CTRL as SYMBOL SHIFT (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 14).

The key click is a sound, and sound only comes through the TV. One owner thought the keyboard felt mushy partly because they had no sound on while typing BASIC (source: [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html)).

## The Classic mode menu

Press **HOME**. Your session is paused and shown in the corner. **B** closes the menu.

| Item | Does |
| --- | --- |
| Media Access | Browse the USB stick, attach or eject tapes |
| Saved games | Four save slots for the attached tape file |
| Default machine settings | Model, tape speed, joystick type and mapping for Classic mode |
| Display options | Same as in Carousel mode |
| Additional options | Language, system options, system information, boot mode, shutdown, legal, factory reset |
| Switch to Carousel mode | Abandons the session |
| Reset machine | Clears memory and restarts with the chosen model |

(source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 10)

## Changing to 128K

Classic mode starts as a 48K. Choose a model in Default machine settings, then **Reset machine** (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 10). See [Machine models](machine-models.md).

## Tapes behave differently here

- In Carousel mode a tape always auto-loads. In Classic mode you can attach a tape without running it, return to BASIC and type `LOAD ""` yourself.
- You can swap or eject tapes at will (**F** ejects in Media select).
- Per-game settings only apply when a tape is auto-launched, not when you attach it and load by hand.
- Auto-launching a program wipes whatever you were doing.

(source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 10)

## Saving your programs

`SAVE "name"` writes to a virtual cassette on the USB stick. See [Saving programs and data to USB](saving-to-usb.md).

## Getting out

HOME → **Switch to Carousel mode** (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 10).

## Related pages

- [Saving programs and data to USB](saving-to-usb.md)
- [Cassette tapes and multi-load games](cassette-tapes-and-multiload.md)
- [Custom system ROMs](custom-roms.md)
- [Machine models](machine-models.md)
