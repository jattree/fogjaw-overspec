# Custom system ROMs

**Summary**: The Spectrum ships with its own replacement for Sinclair's system ROM; this page explains why, when the original ROMs are worth adding, and exactly where the files go.

**Sources**: [Retro Games, using custom ROMs](https://retrogames.biz/support/thespectrum/using-custom-roms/), [the manual](https://retrogames.biz/support/thespectrum/manuals/), [The Register](https://www.theregister.com/2025/12/01/the_spectrum/), [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html), [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues)

**Last updated**: 2026-11-25

---

## What "ROM" means here

On a ZX Spectrum the ROM is the built-in system software: BASIC and the routines programs call to print, read keys and load tapes. On this page it does not mean a game file.

## Why The Spectrum has its own

The built-in ROM contains no Sinclair code. It is TokenSE by Andrew Owen, based on his earlier OpenSE BASIC with Spectrum-style single-key keyword entry added (source: [The Register](https://www.theregister.com/2025/12/01/the_spectrum/)). The Register's account is that the Sinclair trademarks and code now sit with Comcast (via Amstrad, then Sky) and no new licences are expected (source: [The Register](https://www.theregister.com/2025/12/01/the_spectrum/)).

Retro Games describes its ROM as "highly compatible" and "sufficient for most uses", but lacking "a few specialist features found in particular on later models" (source: [Retro Games, using custom ROMs](https://retrogames.biz/support/thespectrum/using-custom-roms/)).

## When to add the originals

- A program does not work with the built-in ROM.
- You need one of the missing later-model features.

(source: [Retro Games, using custom ROMs](https://retrogames.biz/support/thespectrum/using-custom-roms/))

Reported cases:

- **Ultimate Play the Game titles**: a reader said the unmodified 48K ROM cured every problem they had with them (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §comments).
- **Manic Pietro**: flickered with the built-in ROM and was steady with Sinclair ROMs (source: [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html)).

If a game still fails with original ROMs, the ROM was not the cause. See [Compatibility](compatibility.md).

## Where the files go

Create this folder on the USB stick: `/THESPECTRUM/roms/`

| Model | File names | Size |
| --- | --- | --- |
| 16K / 48K | `48.rom` | one 16K file |
| 128K / Universal | `128-0.rom`, `128-1.rom` | two 16K files |
| +2A | `plus3-0.rom`, `plus3-1.rom`, `plus3-2.rom`, `plus3-3.rom` | four 16K files |

(source: [Retro Games, using custom ROMs](https://retrogames.biz/support/thespectrum/using-custom-roms/); [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 10)

The names must match exactly. The stick has to be plugged in for the replacements to be used; they are read from the stick, not copied into the machine. That last point is our reading of "for The Spectrum to use instead of its own" and needs verification on a unit.

**Contradiction**: Retro32's copy of the table lists three +2A files starting at `plus3-1.rom`. Retro Games' own page and manual list four, starting at `plus3-0.rom`. Use Retro Games' list (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues); [Retro Games, using custom ROMs](https://retrogames.biz/support/thespectrum/using-custom-roms/)).

## Where the files come from

Retro Games' condition is that "you own the original ZX Spectrum ROM chips" (source: [Retro Games, using custom ROMs](https://retrogames.biz/support/thespectrum/using-custom-roms/)).

The Register adds that Amstrad permitted non-commercial distribution of the ROM images, which is why they can be used legally but Retro Games cannot sell the machine with them (source: [The Register](https://www.theregister.com/2025/12/01/the_spectrum/)).

A reader notes the images come with the Fuse emulator, in its `roms` folder (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §comments). Fuse's file names are the same ones The Spectrum expects; that is our own observation and has not been tested on a unit.

## Related pages

- [Compatibility](compatibility.md)
- [Machine models](machine-models.md)
- [USB sticks](usb-sticks.md)
- [Hardware and internals](hardware-internals.md)
