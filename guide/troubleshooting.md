# Troubleshooting

**Summary**: A symptom-first index of everything that commonly goes wrong with The Spectrum, each pointing to the fix.

**Sources**: [the manual](https://retrogames.biz/support/thespectrum/manuals/), [Retro Games, power reset](https://retrogames.biz/support/thespectrum/faq/power-reset/), [Retro Games, fast charger](https://retrogames.biz/support/thespectrum/faq/fast-charger/), [Retro Games, using usb sticks](https://retrogames.biz/support/thespectrum/faq/using-usb-sticks/), [Retro Games, file limit](https://retrogames.biz/support/thespectrum/faq/file-limit/), [Retro Games, hdmi lag](https://retrogames.biz/support/thespectrum/faq/hdmi-lag/), [Retro Games, using monitors](https://retrogames.biz/support/thespectrum/faq/using-monitors/), [Retro Games, factory test fix](https://retrogames.biz/support/thespectrum/faq/factory-test-fix/), [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/), [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), our own check

**Last updated**: 2026-12-10

---

Start with the power supply. Retro Games names it as the first thing to check for any instability (source: [Retro Games, power reset](https://retrogames.biz/support/thespectrum/faq/power-reset/)).

## It will not start

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| No light, nothing on screen | Fast charger, weak charger, or bad cable | Plain 5 V USB-A charger, 1 A or more; swap the cable; unplug sticks and pads. [Power supply](power-supply.md) |
| Light on, blank screen | HDMI cable or wrong input | Check both ends; try another cable |
| Light on, blank screen after changing TV | Video mode the TV cannot show | Forced factory reset. [Factory reset](factory-reset.md) |
| A "factory test" screen on a new unit | Shipped in test mode | Retro Games' small fix file. [Firmware updates](firmware-updates.md) |
| Black screen when a stick is in at power-on | Reported for a stick on an internal port only | Insert after start-up. [Hardware and internals](hardware-internals.md) |

(source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 15; [Retro Games, fast charger](https://retrogames.biz/support/thespectrum/faq/fast-charger/); [Retro Games, factory test fix](https://retrogames.biz/support/thespectrum/faq/factory-test-fix/))

## It misbehaves

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Switches off, resets, picture glitches | Power supply or cable | Change both. 2 A if sticks and pads are attached. [Power supply](power-supply.md) |
| Unstable with a USB hub | Unpowered hub | Powered hub only. [Power supply](power-supply.md) |
| Gets warm | Normal | Keep the top rear uncovered |
| Picture lags behind your inputs | TV processing | TV Game Mode. [Display and sound](display-and-sound.md) |
| Games look tall and narrow, with dark bands inside the TV's black bars | TV set to 4:3 for this input | Set the TV's picture size to 16:9. [Display and sound](display-and-sound.md) |
| No sound on a monitor | DVI, or no speakers | HDMI audio extractor. [Display and sound](display-and-sound.md) |
| All my saves have gone | Power button held during start-up | Press once and let go in future. [Factory reset](factory-reset.md) |
| Suspended game vanished | Another game was started, or the machine was shut down | Save to a slot first. [Save slots and rewind](save-slots-and-rewind.md) |

(source: [Retro Games, power reset](https://retrogames.biz/support/thespectrum/faq/power-reset/); [Retro Games, using usb hubs](https://retrogames.biz/support/thespectrum/faq/using-usb-hubs/); [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 15; [Retro Games, hdmi lag](https://retrogames.biz/support/thespectrum/faq/hdmi-lag/); [Retro Games, using monitors](https://retrogames.biz/support/thespectrum/faq/using-monitors/); [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues); our own check)

## USB stick

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Stick not detected | Not enough current | Try a stronger charger first: it costs you nothing on the stick. [Power supply](power-supply.md) |
| Stick still not detected | exFAT or NTFS; no MBR; first partition over 32 GB | Copy your files off it, then reformat, or use a ready-made image. [USB sticks](usb-sticks.md) |
| Some files missing from the list | Too many files in one folder (about 256) | Split into folders. [USB sticks](usb-sticks.md) |
| A file type is not listed at all | Unsupported format | [Loading your own games](loading-your-own-games.md) |
| Firmware update not offered | File in a folder, zipped, or stick in the wrong socket | [Firmware updates](firmware-updates.md) |

(source: [Retro Games, using usb sticks](https://retrogames.biz/support/thespectrum/faq/using-usb-sticks/); [Retro Games, file limit](https://retrogames.biz/support/thespectrum/faq/file-limit/); [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/))

## Games

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Pad does nothing in a built-in game | Kempston not chosen in the game's menu | [Controllers and joysticks](controllers-and-joysticks.md) |
| Pad does nothing in a USB game | Old firmware, or joystick type mismatch | Update to 1.0.3; match the type. [Controllers and joysticks](controllers-and-joysticks.md) |
| Buttons are wrong or the pad is unrecognised | Missing layout | `gamecontrollerdb.txt`. [Controllers and joysticks](controllers-and-joysticks.md) |
| Second pad does nothing | Only Sinclair IF 2 has two joysticks | [Controllers and joysticks](controllers-and-joysticks.md) |
| USB game crashes, flickers or will not load | Model, ROM or the file itself | Work through [Compatibility](compatibility.md) |
| 128K game has no music | Running as 48K | [Machine models](machine-models.md) |
| Tape game takes minutes to load | `.tzx` / `.pzx` load in real time | Raise tape loading speed, or use a `.tap`. [Loading your own games](loading-your-own-games.md) |
| Game asks for the next tape | Multi-tape game | HOME + S. [Cassette tapes and multi-load games](cassette-tapes-and-multiload.md) |
| Part two of a game is missing | It unlocks when part one is completed | [Built-in and hidden games](built-in-and-hidden-games.md) |
| Rewind will not open | Old firmware | Update to 1.0.3. [Save slots and rewind](save-slots-and-rewind.md) |
| Colours garbled in a new game | ULAplus on with no palette | Turn off extended colours. [Display and sound](display-and-sound.md) |

## BASIC and saving

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Border goes red on SAVE | Save failed; stick missing or removed | Reinsert and save again. [Saving programs and data to USB](saving-to-usb.md) |
| Cannot find what I saved | It went to a `_WR` tape file named by rule | [Saving programs and data to USB](saving-to-usb.md) |
| A game's own save does not appear on the stick | Custom save routine | Use a save slot. [Saving programs and data to USB](saving-to-usb.md) |

## Still stuck

Retro Games' support pages are at retrogames.biz/links/support/thespectrum. For third-party programs they refer owners to community forums and Facebook groups (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 15). Retro32 points to "The Spectrum" Facebook group (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues)).

## Related pages

- [Power supply](power-supply.md)
- [USB sticks](usb-sticks.md)
- [Compatibility](compatibility.md)
- [Factory reset](factory-reset.md)
