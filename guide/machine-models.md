# Machine models

**Summary**: Which ZX Spectrum models The Spectrum can behave as, how to choose one, and what the "Universal" model is for.

**Sources**: [the manual](https://retrogames.biz/support/thespectrum/manuals/), [James's Kingdom](https://sites.google.com/site/jamesskingdom/Home/computers-exposed/the-spectrum), [The Register](https://www.theregister.com/2025/12/01/the_spectrum/), [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html)

**Last updated**: 2026-11-25

---

## What it emulates

The box lists 16K, 48K, 128K, +2 and +2A (source: [James's Kingdom](https://sites.google.com/site/jamesskingdom/Home/computers-exposed/the-spectrum), §Overview). The case looks like a 48K, but 128K games run with 128K sound (source: [The Register](https://www.theregister.com/2025/12/01/the_spectrum/)).

## Choosing a model for a game

Select the file in the USB browser, press **SPACE**, and change **ZX Spectrum model**. The default is 48K, though the machine tries to guess from the file name (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 8).

If a 128K game starts in 48K mode with no music, or crashes on loading, this setting is the first thing to change.

## The Universal model

The 128K, +2 and +2A are almost the same machine, but small design changes between them broke some games, and publishers re-released titles to suit. Universal is a blend of all of them that "should work in most cases" (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 8).

Try Universal first for a 128K game of unknown vintage. If it misbehaves, try the specific model the release was made for.

## In Classic mode

Classic mode starts as a 48K. Change it in **Default machine settings**, then choose **Reset machine** for it to take effect (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 10). One owner picked "128K/+2" there and got the 128K start-up screen after the reset (source: [James's Kingdom](https://sites.google.com/site/jamesskingdom/Home/computers-exposed/the-spectrum), §Getting started).

The exact wording of the model list on screen has not been checked by us.

## What it does not offer

- No Pentagon or other clone timings (source: [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html)).
- Memory stops at 128K (source: [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html)).
- Speed is fixed at the standard 3.5 MHz; there is no turbo (source: [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html)).
- No disk drive: +2A is offered, the disk-equipped +3 is not, and no disk image formats load. See [Loading your own games](loading-your-own-games.md).

## Models and system ROMs

Each model uses its own system ROM. The built-in ROMs are Retro Games' own, and they lack "a few specialist features found in particular on later models". Original ROMs can be supplied per model. See [Custom system ROMs](custom-roms.md).

## Related pages

- [Loading your own games](loading-your-own-games.md)
- [Custom system ROMs](custom-roms.md)
- [Compatibility](compatibility.md)
