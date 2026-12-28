# Controllers and joysticks

**Summary**: How to get a USB pad or joystick working in built-in and USB games, including joystick types, button mapping, two players and unrecognised controllers.

**Sources**: [the manual](https://retrogames.biz/support/thespectrum/manuals/), [Retro Games, controller configuration](https://retrogames.biz/support/thespectrum/controller-configuration/), [Retro Games, joy compatibility](https://retrogames.biz/support/thespectrum/faq/joy-compatibility/), [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/), [James's Kingdom](https://sites.google.com/site/jamesskingdom/Home/computers-exposed/the-spectrum), [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), [Video Games Chronicle](https://www.videogameschronicle.com/review/the-spectrum/), [Time Extension](https://www.timeextension.com/reviews/the-spectrum-does-sir-clive-sinclairs-legacy-proud)

**Last updated**: 2026-11-25

---

No controller is supplied. Every built-in game can be played on the keyboard (source: [Video Games Chronicle](https://www.videogameschronicle.com/review/the-spectrum/)).

## The idea that trips people up

An original Spectrum had no joystick port. Joysticks plugged into add-on interfaces, and each game supported some of them. The Spectrum imitates those interfaces, so two things must agree:

1. The **joystick type** The Spectrum presents: Kempston, cursor keys, or Sinclair Interface 2.
2. The **control option chosen inside the game**.

(source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 8)

Kempston is the default and the most widely supported (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 3).

## Built-in games

Plug the pad in and start the game. Most then need **Kempston joystick** selected from the game's own start menu. A few do not support Kempston; press **Q** on the carousel for that game's control help (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 3).

Example: Alien Girl offers 1 keyboard, 2 controller, 3 Sinclair. One owner found option 3 not valid on The Spectrum (source: [James's Kingdom](https://sites.google.com/site/jamesskingdom/Home/computers-exposed/the-spectrum), §Getting started).

## Games from USB

Select the file, press **SPACE**, then:

- **Joystick type**: pick one the game supports, and pick the same in the game.
- **Map controls**: shows a pad diagram. Press **M** to edit. For each button, choose an action and press **M**, press **L** to keep it, **F** to clear it, or **D** to switch between joystick actions and keyboard keys.

(source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 8)

Eleven pad buttons can be assigned; HOME/Start is reserved. A button takes one key only (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 8).

**Keyboard-only games**: map the D-pad to the game's keys, for example Q, A, O, P. The game sees key presses (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 8).

**"Up to jump" games**: map a spare button to joystick-up as well (source: [Video Games Chronicle](https://www.videogameschronicle.com/review/the-spectrum/)).

Update to firmware 1.0.3 if the joystick is ignored in USB games (source: [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/)).

## Two players

- Two real joysticks at once only exist on **Sinclair IF 2**. Set that type if both pads are mapped as joysticks.
- Otherwise map pad 2 to keyboard keys, so the game sees one joystick and one keyboard player.
- Start the game with a pad and that pad becomes player 1. Start it from the keyboard and the pads are numbered in the order they were detected, so you may need to try both.

(source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapters 8 and 14)

## Which controllers work

Retro Games' own THEGAMEPAD, THEJOYSTICK and THECXSTICK work, and so do "some third-party controllers" (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 14). Retro Games says it can only test a small number (source: [Retro Games, joy compatibility](https://retrogames.biz/support/thespectrum/faq/joy-compatibility/)). Reviewers found most USB pads simply worked (source: [Time Extension](https://www.timeextension.com/reviews/the-spectrum-does-sir-clive-sinclairs-legacy-proud)).

Retro32 dislikes Retro Games' own pad and joystick and recommends a DB9-to-USB adapter (they use Immortal Joysticks') with an original Atari, Amiga or Mega Drive stick (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §Can I use an Amiga / DB9 Atari joystick?).

Connect no more than one joystick during a firmware update (source: [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/)).

## A controller that is not recognised properly

Put a file named `gamecontrollerdb.txt` on the USB stick. The Spectrum searches it for an entry matching each connected controller and uses that in place of its internal one.

- The format is the SDL game controller database. Entries and tools: https://github.com/gabomdq/SDL_GameControllerDB
- Only **Linux** entries are read.
- Keep the file small: just the Linux lines for your controllers.

(source: [Retro Games, controller configuration](https://retrogames.biz/support/thespectrum/controller-configuration/))

The default entries for Retro Games' own controllers are printed on that support page if you want to alter them (source: [Retro Games, controller configuration](https://retrogames.biz/support/thespectrum/controller-configuration/)).

## Typing with a pad

Hold **H** and press **M** on a Retro Games pad (Start and Back on an Xbox-style pad) for an on-screen keyboard. **A** presses the highlighted key, **B** is ENTER, **Y** is SPACE. The same combination closes it (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapters 12 and 14).

## Other USB devices

A standard USB keyboard works like the built-in one: **SHIFT** is CAPS SHIFT and **CTRL** is SYMBOL SHIFT (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 14).

The manual lists mice among the devices that may be connected, but documents no mouse support in games. A reader asked for Kempston mouse support (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 16; [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §comments).

## Related pages

- [Key shortcuts](key-shortcuts.md)
- [Loading your own games](loading-your-own-games.md)
- [Troubleshooting](troubleshooting.md)
