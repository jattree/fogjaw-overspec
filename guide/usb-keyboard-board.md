# The USB and keyboard board

**Summary**: What is known about the small "THE Spectrum-USB" board inside the case that reads the keyboard and carries three USB sockets, including one owner's report of using it as a stand-alone USB keyboard.

**Sources**: a post in the ZX Spectrum Facebook group, [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), [The Register](https://www.theregister.com/2025/12/01/the_spectrum/), our own check

**Last updated**: 2026-12-03

---

The owner photographed the hub chip and connector markings on this unit. The stand-alone USB keyboard experiment below comes from a community report. (Sources: our own check and a post in the ZX Spectrum Facebook group.)

## The board

Printed on it: "THE Spectrum-USB © 2024 Retro Games Ltd". Two revisions appear in photos: `V1-2024-7-1A` and `V1-2024-11-27A` (source: a post in the ZX Spectrum Facebook group).

Visible on the board (source: a post in the ZX Spectrum Facebook group):

- Three USB-A sockets, marked USB1 to USB3. These are the grouped three on the back of the case.
- A push switch marked S1 with "F5" printed beside it. Evidently the HOME button, which is reported to send F5.
- Two flat connectors for the keyboard membrane tails, one of 5 tracks and one of 8.
- U1, a 28-pin chip beside a 12 MHz crystal.
- U2, a small square chip near the membrane connectors.
- A two-pin header marked TEST.
- J1, the flat-cable connector to the main board.

**U1 is an `FE1.1s` USB 2.0 hub** (lot code `LG31732A3A69`), read off the chip on our own unit — so the three grouped sockets hang off a four-port hub. U2 is a small QFN with no legible part number; from the layout it is the keyboard-matrix controller (that part is still inferred). The membrane FFC carries the ZX Spectrum keyboard matrix: columns `C2 C3 C4 C5` and rows `R0–R7`, with 1K pull arrays (`RR1`, `RR2`). (source: our own check)

## The cable to the main board

The pads beside J1 are labelled, in order: **5V, D−, D+, GND, H, KEY** (source: a post in the ZX Spectrum Facebook group). The matching connector on the main board is labelled 5V, D−, D+, GND (source: a post in the ZX Spectrum Facebook group).

So four of the lines are an ordinary USB connection. The other two:

| Line | What is known |
| --- | --- |
| KEY | Measured at 3.2 V on a running machine by Retro32. Reported to be the reset line of the board's USB controller: the board does nothing until KEY is held at 3.3 V. |
| H | Measured at 0.25 V by Retro32. Purpose unknown. |

(source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §Can you turn it into the best USB keyboard ever?; a post in the ZX Spectrum Facebook group)

The Register mentions a UART on this board used to measure the TV's response time (source: [The Register](https://www.theregister.com/2025/12/01/the_spectrum/)). Whether that is what H carries is not known.

## Using it as a USB keyboard

**The failed attempt.** Retro32 wired the board's 5 V, ground and data lines to a USB plug. Nothing registered and the keyboard chip got very hot. Taking D+ and D− from a powered board also failed (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §Can you turn it into the best USB keyboard ever?).

**The reported fix.** An owner, in a comment in the ZX Spectrum Facebook group (2 December 2024), wrote that the board works as a USB keyboard once the controller's reset is released "by applying 3.3V to Key". Having only 5 V available, they used a resistor divider: 2.4 kΩ from KEY to 5 V and 4.7 kΩ from KEY to ground. Their own words on it: "not recommended as we know little about the secret chip", and "WARRANTY WILL BE VOID AND YOU CAN DESTROY YOUR DEVICE" (source: a post in the ZX Spectrum Facebook group).

That explains Retro32's result: KEY was left unconnected, so the controller stayed in reset.

**What the keyboard sends.**

- The HOME button sends F5 (source: a post in the ZX Spectrum Facebook group).
- The keyboard shows up as two USB keyboard devices, not one (source: [The Register](https://www.theregister.com/2025/12/01/the_spectrum/)).
- Which key codes CAPS SHIFT and SYMBOL SHIFT send is not recorded. On the machine itself a plugged-in PC keyboard uses SHIFT and CTRL for them (see [Controllers and joysticks](controllers-and-joysticks.md)), which suggests the built-in keyboard may send the same. Unverified.

## Open questions

- What H does, and whether it must be connected.
- Whether a supply of exactly 3.3 V on KEY is safer than the divider.
- The identity of the two chips.
- Whether both board revisions behave the same.

## Related pages

- [Hardware and internals](hardware-internals.md)
