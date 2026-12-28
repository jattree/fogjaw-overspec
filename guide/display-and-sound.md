# Display and sound

**Summary**: Video modes, TV lag, monitors, picture options, and the fact that sound only comes out over HDMI.

**Sources**: [the manual](https://retrogames.biz/support/thespectrum/manuals/), [Retro Games, using monitors](https://retrogames.biz/support/thespectrum/faq/using-monitors/), [Retro Games, hdmi lag](https://retrogames.biz/support/thespectrum/faq/hdmi-lag/), [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html), [James's Kingdom](https://sites.google.com/site/jamesskingdom/Home/computers-exposed/the-spectrum), [The Register](https://www.theregister.com/2025/12/01/the_spectrum/), [Video Games Chronicle](https://www.videogameschronicle.com/review/the-spectrum/), our own check

**Last updated**: 2026-12-10

---

## Video output

- **720p over HDMI**, at 50 Hz or 60 Hz (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 2).
- Retro Games recommends **50 Hz** where the TV supports it (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 2). Spectrum games were written for 50 Hz, so this gives the original speed and smooth scrolling (source: [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html)).
- The 256 × 192 picture is scaled up in whole-number steps at 4:3, so there are no shimmer patterns (source: [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html); [The Register](https://www.theregister.com/2025/12/01/the_spectrum/)).

## Picture looks tall and narrow

720p is a widescreen (16:9) signal. The Spectrum's 4:3 picture sits in the middle of it, with black bars or a picture frame at the sides (source: our own check).

Games may look taller than they are wide, with the TV's own black bars around the picture and a second, darker pair inside them. That means the TV is set to show this HDMI input at 4:3 and is squeezing the whole widescreen picture. In the TV's settings for that input, set the picture size to **16:9**. TVs also call this aspect ratio, picture format or zoom. Do not use 4:3, or a zoom or wide mode that stretches or crops the picture. (source: our own check)

We saw this on our own unit while it was running the project's test firmware. Retro Games' firmware also sends 720p, so the same TV setting should apply, but we have not checked it with the stock firmware.

## Picked a mode the TV cannot show

There is no key to switch back blind. Either connect a TV that can show it and use Options → Advanced options → Factory reset, or force a factory reset. Both wipe saved games for the built-in titles. See [Factory reset](factory-reset.md) (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 15).

Always run the 20-second test (**F**) on the Television settings screen before accepting a mode. See [Quick start](quick-start.md).

## Lag

Switch the TV's HDMI input to Game Mode. Retro Games says the machine itself is tuned for the lowest lag and that the TV's picture processing is what adds delay (source: [Retro Games, hdmi lag](https://retrogames.biz/support/thespectrum/faq/hdmi-lag/)).

The Register reports the designers cut emulation latency to about 40 ms, against 100 to 150 ms for a typical desktop emulator (source: [The Register](https://www.theregister.com/2025/12/01/the_spectrum/)). Nobody in our sources measured it independently.

## Monitors

The machine is meant for a 720p television. Some HDMI monitors work. HDMI-to-DVI adapters may give a picture, but **DVI carries no sound**, and Retro Games does not support it (source: [Retro Games, using monitors](https://retrogames.biz/support/thespectrum/faq/using-monitors/); [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 15). One owner reports it working on a projector (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §comments).

## Sound

**HDMI is the only audio output.** There are no other audio sockets (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §Connecting to a Monitor). The case has a speaker grille underneath like the original, but our sources do not report any sound coming from the case itself (source: [James's Kingdom](https://sites.google.com/site/jamesskingdom/Home/computers-exposed/the-spectrum), §Getting started). Not checked by us.

- Screen without speakers, or headphones wanted: use an HDMI audio extractor, which splits the sound out to a 3.5 mm, RCA or optical socket (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §Connecting to a Monitor). One owner used an HDMI-to-VGA adapter with a 3.5 mm audio output the same way (source: [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html)).
- USB speakers are not used as an audio device, per one reader (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §comments). Needs verification.
- Options → Advanced options → System options sets the **menu music** volume only. Game volume is set on the TV (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 6).

## Picture options

Options → Display options. These affect games only, not the menus.

| Option | Effect |
| --- | --- |
| Sharp pixels | Square-edged pixels, no scanlines |
| Enable CRT effect | Scanlines with softened pixel edges |
| ZX Spectrum border size | From none to full; can be overridden per game |
| Enable extended colours | ULAplus palettes |
| Choose frame | Artwork around the picture |

(source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 6)

The box says 12 frames; one owner counted 13 on the machine (source: [James's Kingdom](https://sites.google.com/site/jamesskingdom/Home/computers-exposed/the-spectrum)). Not checked by us.

One owner finds normal and BRIGHT colours too close together compared with a real Spectrum (source: [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html)).

## Extended colours (ULAplus)

ULAplus is an add-on palette system by Andrew Owen that lets the Spectrum show more colours (source: [The Register](https://www.theregister.com/2025/12/01/the_spectrum/)).

- Built-in games each have an alternative palette designed for them, switched on by this option (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 6).
- Modern games written for ULAplus detect it and use it.
- Old games are not improved by it unless you load a palette file before the game.
- Games made with Arcade Game Designer may show garbled colours if the author supplied no palette. Turn the option off for those.

(source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 8; [The Register](https://www.theregister.com/2025/12/01/the_spectrum/))

## Cables

Reviewers found the supplied HDMI cable short, which forces you to sit close with the keyboard on your lap (source: [Video Games Chronicle](https://www.videogameschronicle.com/review/the-spectrum/)). A longer HDMI cable or a controller solves it.

## Related pages

- [Factory reset](factory-reset.md)
- [Troubleshooting](troubleshooting.md)
- [Limitations and complaints](limitations-and-complaints.md)
