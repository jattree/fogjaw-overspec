# Cassette tapes and multi-load games

**Summary**: How to handle games that span several tape files or ask you to stop, start or rewind the tape.

**Sources**: [the manual](https://retrogames.biz/support/thespectrum/manuals/), [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/)

**Last updated**: 2026-11-25

---

## Games on two or three tape files

1. In the USB file browser, select tape 1 with **M**.
2. Add tape 2, then tape 3, with **K**. (Pressing M again would replace the selection instead of adding to it.)
3. Press **ENTER** to start.
4. When the game asks for the next tape, hold **HOME** and press **S**. Each press moves to the next tape and wraps round to the first.

Three files is the most you can pick this way (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 7).

## Games on four or more tape files: playlists

Make a text file ending in `.m3u` that lists the tape files, one per line:

```
TAP Files/Game A tape 1 of 2.tap
TAP Files/Game A tape 2 of 2.tap
```

- Paths are relative to the playlist file. No leading slash.
- Use forward slashes, not Windows backslashes.
- `.tap`, `.tzx` and `.pzx` files can all be listed.

Select the playlist with **M**, start with **ENTER**, and swap tapes with **HOME + S** as above (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 7).

A playlist is worth making even for a two-tape game, because the four save slots then belong to the playlist. Without one, the slots change when you switch tape (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 7).

## Stopping, starting and rewinding the tape

Hold **HOME** and press **A** for the tape navigation panel. It works like a cassette deck: pause, play, forward and rewind (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 9).

What the position counter means:

- **TZX / PZX**: `program . percent / number of programs`. You move between the start points of each program on the tape.
- **TAP**: `block . percent / number of blocks`. TAP files have no program markers, so you move block by block. Blocks usually come in pairs, a header then its data.

Most of the time you do not need the panel. The tape only advances when a program is actually trying to load, so a multi-load game normally picks up where it left off (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 9).

Firmware 1.0.3 improved navigation of `.tap` files (source: [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/)).

## Loading a tape without auto-running it

In Carousel mode a tape always auto-loads. In [Classic mode and BASIC](classic-mode-and-basic.md) you can attach a tape, go back to BASIC and type `LOAD ""` yourself, and swap tapes whenever you like (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 10).

## Related pages

- [Loading your own games](loading-your-own-games.md)
- [Classic mode and BASIC](classic-mode-and-basic.md)
- [Saving programs and data to USB](saving-to-usb.md)
