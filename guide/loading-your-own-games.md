# Loading your own games

**Summary**: Which file types The Spectrum loads from a USB stick, how to start one, and the per-game settings worth knowing.

**Sources**: [the manual](https://retrogames.biz/support/thespectrum/manuals/), [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/), [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues)

**Last updated**: 2026-11-25

---

## File types it shows

| Kind | Extensions | Loads |
| --- | --- | --- |
| Cassette tape | `.tap` | Instantly |
| Cassette tape | `.tzx`, `.pzx` | In real time, with the loading noise and border stripes (can be sped up) |
| Snapshot | `.szx`, `.z80`, `.sna` | Instantly |
| Cartridge (Interface 2) | `.rom` | Instantly |
| Playlist | `.m3u` | A list of tape files for multi-tape games |

(source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 7)

Anything else is hidden. The list has **no disk image formats**, so +3 disk and TR-DOS releases cannot be loaded. A reader who tried `.trd` files reported no luck (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §comments, Chris, 2026-02-18).

A cartridge `.rom` is a game. Do not confuse it with the system ROM files described in [Custom system ROMs](custom-roms.md), which share the extension (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 7).

## Which type to pick

When a game exists in several forms, try them in this order:

1. `.tap` for speed.
2. `.tzx` or `.pzx` if the `.tap` fails or you want the authentic load.
3. A snapshot as the last resort.

This ordering is our advice, drawn from the reports in [Compatibility](compatibility.md); it is not Retro Games' wording.

## Starting a game

1. Prepare the stick as described in [USB sticks](usb-sticks.md) and plug it in.
2. A new carousel entry appears, titled **USB Media Access**. Select it and press **M**.
3. Move with **O P Q A**. **M** opens a folder or selects a file. **L** steps back out of a folder.
4. The chosen file's name appears under "Current media". Press **ENTER** to start it, or **SPACE** to change its settings first.
5. **B** returns to the carousel.

(source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 7)

## Settings for a program (SPACE)

| Setting | What it does |
| --- | --- |
| ZX Spectrum model | Defaults to 48K, or a guess from the file name. See [Machine models](machine-models.md). |
| Border size | How much of the Spectrum border to show for this game. |
| Tape loading speed | Speeds up `.tzx` and `.pzx` loading. A 128K game can take over ten minutes at normal speed. |
| Enable extended colours | ULAplus palette support. See [Display and sound](display-and-sound.md). |
| Joystick type | Kempston, cursor keys or Sinclair Interface 2. |
| Map controls | Assign pad buttons to joystick actions or keys. |

(source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 8)

Joystick set-up is covered in [Controllers and joysticks](controllers-and-joysticks.md).

## Saving your place

A USB program gets the same four save slots as a built-in game. Press **A** on the carousel with USB Media Access highlighted; the slots shown belong to whichever file is currently selected on the stick, so select the game first (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 7). See [Save slots and rewind](save-slots-and-rewind.md).

## Multi-tape games

Covered in [Cassette tapes and multi-load games](cassette-tapes-and-multiload.md).

## If the joystick does nothing in a USB game

Update to firmware 1.0.3. It makes Kempston the default, which fixes joysticks not being detected for USB programs until settings had been saved (source: [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/)). See [Firmware updates](firmware-updates.md).

## Related pages

- [USB sticks](usb-sticks.md)
- [Machine models](machine-models.md)
- [Compatibility](compatibility.md)
- [Cassette tapes and multi-load games](cassette-tapes-and-multiload.md)
