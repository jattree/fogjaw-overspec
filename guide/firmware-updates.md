# Firmware updates

**Summary**: Which firmware versions exist, what each changed, and how to install an update safely.

**Sources**: [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/), [Retro Games, factory test fix](https://retrogames.biz/support/thespectrum/faq/factory-test-fix/), [the manual](https://retrogames.biz/support/thespectrum/manuals/), [Retro Games, manuals](https://retrogames.biz/support/thespectrum/manuals/), [James's Kingdom](https://sites.google.com/site/jamesskingdom/Home/computers-exposed/the-spectrum), [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), [Retro32, hidden games](https://www.retro32.com/blogs/articles/how-to-unlock-the-9-hidden-games-on-the-spectrum), our own check

**Last updated**: 2026-12-30

---

## Current version

**1.0.3** is the only version on Retro Games' download page as of 2026-11-25 (source: [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/)). The page carries no release date. The full manual on the site still describes itself as covering v1.0.1 (source: [Retro Games, manuals](https://retrogames.biz/support/thespectrum/manuals/)).

| File | Size | SHA-256 |
| --- | --- | --- |
| `thespectrum-mini-upgrade-v1.0.3.rup` | 15.74 MB | `b6483b55cdd3d3681e55efc16e49ca906360d6fac0b33696185151e2ca033dd6` |

(source: [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/))

We downloaded the file on 2026-11-25 and its checksum matched (source: our own check). "mini-upgrade" is just Retro Games' file naming; this is the firmware for the full-size machine. The file is a sealed package that the machine reads for itself. It is not a zip and does not open on a PC, so copy it to the stick unchanged.

## Check what you have

Options → Advanced options → **System information** shows the build (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 13). A unit on launch firmware showed a build date of 1 August 2024 (source: [James's Kingdom](https://sites.google.com/site/jamesskingdom/Home/computers-exposed/the-spectrum), §Getting started).

## Installing

1. Download the `.rup` file. If it came in a zip, unzip it.
2. Copy it to the **root** of a FAT32, MBR stick. Not inside a folder. See [USB sticks](usb-sticks.md).
3. Power the machine from a good **2 A** supply. **Not from a TV's USB socket.**
4. Unplug everything else. At most one joystick; no hub.
5. Put the stick in the socket **next to the HDMI port**.
6. Options → Advanced options → System information.
7. The machine offers **Update** or Cancel. Choose Update.
8. Leave it alone until the progress bar finishes and it restarts itself. Do not remove the stick or the power.

(source: [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/))

Check the version afterwards by repeating step 6.

**You cannot go back.** A firmware older than the installed build will not install (source: [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/)).

Retro Games provides updates at your own risk (source: [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/)).

This page is about Retro Games' own firmware. There is community firmware as well: [FogJaw OverSpec: community firmware](fogjaw-overspec.md).

## No update is offered

Check each install rule above. This list is ours, worked out from those rules, and has not been tested on a unit:

- The file is in a folder, or still zipped.
- The stick is not FAT32 with an MBR.
- The stick is in a hub, or not in the socket by the HDMI port.
- The machine already has that version or a newer one.

## Version history

| Version | Changes |
| --- | --- |
| 1.0.0 | The version number on the "factory test disable" file; see below. Presumably the launch firmware, though no source says so. |
| 1.0.1 | Improved saving to USB from Classic mode and `.tap` navigation. **Withdrawn a day after release** because some users had compatibility problems. |
| 1.0.2 | The 1.0.1 changes, plus Kempston as the default joystick (fixes joysticks not detected in USB programs) and a fix for a saving error 1.0.1 introduced. |
| 1.0.3 | Everything below. |

(source: [James's Kingdom](https://sites.google.com/site/jamesskingdom/Home/computers-exposed/the-spectrum), §Updating the firmware; [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues))

### 1.0.3 in full

- Supports games and demos that perform per-scanline page flips or palette updates.
- Allows keyboard tokens in SAVE file names.
- Makes Kempston the default joystick.
- Improves virtual cassette navigation of `.tap` files.
- Improves saving to USB from Classic mode.
- Improves undocumented Z80 behaviour.
- Fixes saving of CODE with no writable media attached.
- Fixes rewind sometimes being unreachable when machine settings or controller mapping had not been set up.

(source: [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/))

Retro32 says 1.0.3 "resolved numerous issues with controls and general usability" and recommends it (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues)).

Unlocked hidden games survive a firmware update (source: [Retro32, hidden games](https://www.retro32.com/blogs/articles/how-to-unlock-the-9-hidden-games-on-the-spectrum)). See [Built-in and hidden games](built-in-and-hidden-games.md).

## A new machine shows a factory test screen

A small number of units shipped still in factory test mode. Retro Games' fix:

1. Download `thespectrum-factory-test-disable-update.zip` from their support page (896 bytes; SHA-256 `2a3ebe945ae45b6560f3522424f71d84b9b8c9818ba9fe47b8b590fb3411602b`).
2. Unzip it and copy `thespectrum-mini-upgrade-v1.0.0.rup` to the root of a FAT32 MBR stick.
3. Use a good supply (2 A recommended), not the TV.
4. With the machine off and the light out, put the stick in the socket next to the HDMI port.
5. **Press and hold the power button for at least 10 seconds**, until the update screen appears, then let go.
6. It restarts at the language screen with the test removed.

Only do this on a brand new unit that shows the factory test (source: [Retro Games, factory test fix](https://retrogames.biz/support/thespectrum/faq/factory-test-fix/)).

## Related pages

- [USB sticks](usb-sticks.md)
- [Power supply](power-supply.md)
- [Compatibility](compatibility.md)
- [Factory reset](factory-reset.md)
- [FogJaw OverSpec: community firmware](fogjaw-overspec.md)
- [Source: Retro Games Ltd support site](source-rgl-support-site.md)
