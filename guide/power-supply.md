# Power supply

**Summary**: The Spectrum needs a plain 5 V charger and will not switch on from a fast charger; this page says what to use and what a weak supply looks like.

**Sources**: [Retro Games, fast charger](https://retrogames.biz/support/thespectrum/faq/fast-charger/), [Retro Games, power reset](https://retrogames.biz/support/thespectrum/faq/power-reset/), [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/), [the manual](https://retrogames.biz/support/thespectrum/manuals/), [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), [PCWorld](https://www.pcworld.com/article/2625256/the-spectrum-review.html), [Time Extension](https://www.timeextension.com/reviews/the-spectrum-does-sir-clive-sinclairs-legacy-proud), [James's Kingdom](https://sites.google.com/site/jamesskingdom/Home/computers-exposed/the-spectrum), [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html)

**Last updated**: 2026-11-25

---

## What to use

- A good branded charger with a **USB-A socket** giving a fixed **5 V at 1 A or more** (source: [Retro Games, fast charger](https://retrogames.biz/support/thespectrum/faq/fast-charger/); [Retro Games, power reset](https://retrogames.biz/support/thespectrum/faq/power-reset/)).
- **2 A** if you plug in a USB stick and more than one controller, for example a tablet charger (source: [Retro Games, power reset](https://retrogames.biz/support/thespectrum/faq/power-reset/)).
- **2 A, and never a TV's USB socket**, while updating firmware (source: [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/)).

No power adapter is supplied (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 2).

## What does not work

**Fast chargers.** Retro Games' wording: fast chargers negotiate the voltage with the device, The Spectrum is only compatible with standard fixed-5 V chargers, and with a fast charger it "will not power on" (source: [Retro Games, fast charger](https://retrogames.biz/support/thespectrum/faq/fast-charger/)).

**Some TV USB sockets.** One reviewer's TV port would not power it (source: [Time Extension](https://www.timeextension.com/reviews/the-spectrum-does-sir-clive-sinclairs-legacy-proud)).

## What owners have used successfully

| Supply | Result | Who |
| --- | --- | --- |
| Older iPhone charger | Worked | PCWorld |
| Modern GaN charger | Did not work | PCWorld |
| Raspberry Pi 4 supply (5 V 3 A, not a fast charger) | Works, their recommendation | Retro32 |
| Xiaomi 3 A phone charger | Worked | James S |
| Power bank at 5 V / 3 A | Worked | Old Machinery |

(source: [PCWorld](https://www.pcworld.com/article/2625256/the-spectrum-review.html); [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §What Power Supply should I use?; [James's Kingdom](https://sites.google.com/site/jamesskingdom/Home/computers-exposed/the-spectrum), §Getting started; [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html))

So the socket shape is not the test. A supply that simply puts out 5 V works; one that waits to negotiate does not. This is our reading of the reports above and needs verification on a unit.

## How much it draws

Retro32 measured just over 300 mA idle, just over 420 mA with a joystick and USB stick attached, and not much above 450 mA in a game. That is under 3 W (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §How much power does the Spectrum Draw?). A 1 A charger is enough for the machine alone; the extra headroom is for what you plug into it.

## Signs of a power problem

- The power light never comes on.
- The machine switches itself off or resets.
- The picture glitches.
- A USB stick is not detected.

Retro Games' advice is to swap **both the charger and the cable**, since a poor cable causes the same faults (source: [Retro Games, power reset](https://retrogames.biz/support/thespectrum/faq/power-reset/); [Retro Games, using usb sticks](https://retrogames.biz/support/thespectrum/faq/using-usb-sticks/)). Unplug controllers and sticks while you test (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 15).

## USB hubs

Use a powered hub only. Do not put the USB stick in the hub; plug it straight into the machine (source: [Retro Games, using usb hubs](https://retrogames.biz/support/thespectrum/faq/using-usb-hubs/)). Retro32 warns that unpowered hubs cause instability (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues)).

## Related pages

- [Troubleshooting](troubleshooting.md)
- [USB sticks](usb-sticks.md)
- [Firmware updates](firmware-updates.md)
