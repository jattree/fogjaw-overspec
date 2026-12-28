# Save slots and rewind

**Summary**: How suspending, the four save slots per game and the 40-second rewind work, and the ways saves get lost.

**Sources**: [the manual](https://retrogames.biz/support/thespectrum/manuals/), [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/), [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), [The Register](https://www.theregister.com/2025/12/01/the_spectrum/)

**Last updated**: 2026-11-25

---

## Suspend

Press **HOME** (or the power button once) during a game. You return to the carousel with a small picture of the paused game in the top-right corner. **ENTER** or **HOME** resumes it (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 3).

A suspended game is **not saved**. It is thrown away if you:

- start another game,
- load a saved game,
- shut the machine down.

(source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapters 3, 4 and 6)

Avoid suspending mid-action; the manual warns it can be hard to pick up again (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 3).

## Save slots

Each game has four slots, drawn as sections of a cassette label.

**To save**: suspend the game, press **A** on the carousel, move to a slot with **O** / **P**, press **M**. This overwrites whatever was in the slot.

**To load**: press **A**, press **Q** to move down to the filled slots if a suspended game is hovering, choose with **O** / **P**, press **M**.

**To protect a slot**: press **F** on it to lock it. Press **F** again to unlock.

(source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 4)

The slots replace the original save-to-tape features, which were removed from the built-in games (source: [The Register](https://www.theregister.com/2025/12/01/the_spectrum/)).

### Slots for USB games

They work the same way but belong to the file currently selected on the stick. Select the game first, then press **A**. For multi-tape games, use a playlist so all the tapes share one set of slots. See [Cassette tapes and multi-load games](cassette-tapes-and-multiload.md) (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 7).

## Rewind

Hold **HOME** and press **O** during play. You can go back up to **40 seconds**.

| Key | Does |
| --- | --- |
| O | Back 10 seconds |
| P | Forward 10 seconds |
| Y | Pause the replay |
| B | Resume play from the point shown, after a 3-2-1 countdown |
| X | Cancel and return to where you were |

Rewind works at any time, including after resuming a saved game (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 5).

If rewind will not open on older firmware, update: 1.0.3 fixed rewind being unreachable when machine settings or controller mapping had not been set up (source: [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/)).

## How saves get lost

- **Factory reset** erases every save for the 48 built-in games. It does not touch saves for USB programs. See [Factory reset](factory-reset.md) (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 6).
- **Holding the power button while the machine starts** is a factory reset. Retro32 warns that holding it too long loses your saves (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues)).
- **Choosing an unsupported video mode** can only be undone with a forced factory reset. See [Display and sound](display-and-sound.md).

## Related pages

- [Key shortcuts](key-shortcuts.md)
- [Factory reset](factory-reset.md)
- [Saving programs and data to USB](saving-to-usb.md)
