# Hardware and internals

**Summary**: What is on the outside of the case, what is inside it, and how the machine produces a ZX Spectrum, with each claim marked by how well it is supported.

**Sources**: [The Register](https://www.theregister.com/2025/12/01/the_spectrum/), [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), [James's Kingdom](https://sites.google.com/site/jamesskingdom/Home/computers-exposed/the-spectrum), [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html), [the manual](https://retrogames.biz/support/thespectrum/manuals/), a post in the ZX Spectrum Facebook group, our own check

**Last updated**: 2026-12-03

---

The owner photographed both boards and verified the serial console on this unit. The manual describes the unit as having no user-serviceable parts. (Sources: our own check and [the manual](https://retrogames.biz/support/thespectrum/manuals/), front matter.)

## Outside

**Rear, in the order one owner lists them**: HOME button, four USB-A sockets (three in a group, one on its own near the HDMI), HDMI marked "TV", USB-C marked 5V DC for power, power light, power button (source: [James's Kingdom](https://sites.google.com/site/jamesskingdom/Home/computers-exposed/the-spectrum), §Overview).

**Base**: five screws, four feet, and a label reading The Spectrum, © 2024 Retro Games Ltd, manufacturer RichCo (Asia) Ltd, input 5 V DC 1 A, model RGL019 (source: [James's Kingdom](https://sites.google.com/site/jamesskingdom/Home/computers-exposed/the-spectrum), §Overview).

**Size**: the same as an original 48K, close enough that original keyboard overlays fit (source: [The Register](https://www.theregister.com/2025/12/01/the_spectrum/)).

**Weight**: 515 g against 555 g for an original 48K (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §How does it compare to the original 48K?).

**Keys**: about 9.6 to 9.7 mm across against 10.0 mm on an original, measured with a caliper, with the printed legends slightly out of position (source: [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html)).

**Heat**: it gets slightly warm underneath near the grille in use, which Retro Games says is normal. Do not cover the top rear of the case (source: [James's Kingdom](https://sites.google.com/site/jamesskingdom/Home/computers-exposed/the-spectrum); [the manual](https://retrogames.biz/support/thespectrum/manuals/), §Chapter 15).

## Inside

Retro32 opened one before switching it on (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues)):

- A **main board** carrying the processor.
- A smaller **USB board** carrying the three grouped USB sockets and the keyboard electronics, joined to the main board by a short flat cable. See [The USB and keyboard board](usb-keyboard-board.md). By elimination the HDMI, power input and the single USB socket are on the main board.
- The **keyboard membrane**, with two tails of 5 and 8 tracks like an original Spectrum's.
- **Metal plates** screwed into the case to add weight.
- A tribute to Sir Clive Sinclair on the inside of the case.
- "Spectrum" misspelt on the main board's printing.
- Some chips with their markings ground off.
- Two unpopulated USB connector positions on the left edge of the main board.

The Register adds that the keyboard matrix is made by an iPad keyboard manufacturer, uses the same connector types as the original in different positions, and that the steel weights are there because the electronics are so light the case would slide about (source: [The Register](https://www.theregister.com/2025/12/01/the_spectrum/)).

## The computer

| Part | Detail | Support |
| --- | --- | --- |
| Processor | Allwinner H3, a quad-core Arm chip | The Register; a reader; under the heatsink on our unit |
| Operating system | Linux (Buildroot 2020.11) | The Register |
| Spectrum | A customised software emulator | The Register |
| Memory | **SK Hynix H5TQ2G63GFR DDR3, 2 gigabit = 256 MB** | read off the chip on our own unit |
| Storage | **Kioxia TC58NVG1S3HTA00 SLC NAND, 2 gigabit = 256 MB** | read off the chip on our own unit |

(source: our own check; [The Register](https://www.theregister.com/2025/12/01/the_spectrum/); [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §comments)

**The memory is 256 MB, confirmed.** We read the RAM chip on our own unit as SK Hynix `H5TQ2G63GFR`, a 2-gigabit (256 MB) DDR3 part. The reader who wrote "2 GB" meant 2 **gigabit**. The storage is a Kioxia `TC58NVG1S3HTA00`, likewise a 2-gigabit (256 MB) SLC NAND (source: our own check).

Because the processor is not a Z80, everything the Spectrum does is emulated. That does not stop machine code or POKEs working. See [Compatibility](compatibility.md).

## The system software

- The ROM is **TokenSE** by Andrew Owen, with no Sinclair code. See [Custom system ROMs](custom-roms.md).
- **ULAplus**, also Owen's, provides the extended colours. See [Display and sound](display-and-sound.md).
- The games on the carousel were traced with SkoolKit to remove their original tape-save code.

(source: [The Register](https://www.theregister.com/2025/12/01/the_spectrum/))

## Serial console (debug UART)

The main board has a **debug serial console** — the standard way to watch the Linux boot and reach a command
line on an Allwinner box. We found it and confirmed it working on our own unit (2026-11-25).

- It is a **4-pin header, labelled on the *back* (solder side)** of the main board, next to the
  "© 2024 Retro Games Ltd" text. Along the row the pins are **`GND · CPUX-UTX · CPUX-URX · VCC-UART`**
  (`CPUX-UTX`/`-URX` are the processor's UART transmit/receive — Linux `ttyS0`).
- Settings are **115200 baud, 8N1, 3.3 V, no flow control**. Wire a 3.3 V USB-serial adapter GND→GND,
  adapter-RX→`CPUX-UTX`, adapter-TX→`CPUX-URX`; leave `VCC-UART`.
- It prints the whole boot: `boot0` → `U-Boot … Retro Games Ltd version 1.1.0` → Linux → a `The Spectrum` banner
  and a `redquarkseven login:` prompt.
- Two nearby back-labelled headers: **`… UBOOT · RECOVERY …`** (a recovery/boot-mode header) and
  **`GND · DP0 · DM0 · 5V`** (the processor's USB port broken out — the one used for low-level recovery/FEL).

The console is for diagnostics and development; nothing an ordinary owner needs. A stock unit's console prompts
for a root password and will not accept a blank one, so you cannot simply log in without it (source:
our own check).

## The people

The manual credits hardware, software, audio, industrial and UX design to Chris Smith, who reverse-engineered the Spectrum's ULA chip and wrote the book *The ZX Spectrum ULA* (source: [the manual](https://retrogames.biz/support/thespectrum/manuals/), §front matter; [The Register](https://www.theregister.com/2025/12/01/the_spectrum/)).

## Lag and the keyboard

The Register reports, from a talk by the makers:

- Emulation latency was brought down to about 40 ms.
- A UART on the USB board measures the TV's response time so the machine can compensate.
- The keyboard appears to the computer as **two separate USB keyboard devices**, to reproduce the original keyboard's ghosting behaviour.

(source: [The Register](https://www.theregister.com/2025/12/01/the_spectrum/))

None of this has been measured independently in our sources.

## Power

Under 0.5 A at 5 V in use. See [Power supply](power-supply.md).

## The spare USB positions (a reader's findings)

A reader fitted sockets to the two empty positions on the main board:

- The **upper** one is the same USB port that feeds the USB board. With a stick there the machine started without its start-up sound and the carousel would not respond. It cannot be used while the USB board is connected.
- The **lower** one fouls a case screw post, so needs a socket on wires. A stick there works only if inserted after the machine has started; present at power-on, the screen stays black. They suspect the port is checked at start-up for updates.

(source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §comments)

So a USB stick cannot be left fitted permanently inside the case by this route. One reader's report; not reproduced.

## Related pages

- [The USB and keyboard board](usb-keyboard-board.md)
- [Custom system ROMs](custom-roms.md)
- [Power supply](power-supply.md)
- [Limitations and complaints](limitations-and-complaints.md)
