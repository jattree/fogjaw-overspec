# USB sticks

**Summary**: How a USB stick must be formatted for The Spectrum to see it, the folder size limit, and which socket to use.

**Sources**: [Retro Games, using usb sticks](https://retrogames.biz/support/thespectrum/faq/using-usb-sticks/), [Retro Games, disk image](https://retrogames.biz/support/thespectrum/disk-image/), [Retro Games, file limit](https://retrogames.biz/support/thespectrum/faq/file-limit/), [Retro Games, using usb hubs](https://retrogames.biz/support/thespectrum/faq/using-usb-hubs/), [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/), [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html)

**Last updated**: 2026-11-25

---

## The rules

1. **FAT32**, not exFAT and not NTFS.
2. A **Master Boot Record (MBR)** partition table, with at least one partition.
3. Only the **first partition** is used, and it must be **32 GB or smaller**.

(source: [Retro Games, using usb sticks](https://retrogames.biz/support/thespectrum/faq/using-usb-sticks/))

Retro Games recommends a stick under 32 GB because it avoids all three problems at once (source: [Retro Games, using usb sticks](https://retrogames.biz/support/thespectrum/faq/using-usb-sticks/)).

## Formatting

**Windows**: use the format tool and pick FAT32 from the File system list. Windows prefers exFAT or NTFS on larger sticks and will not offer FAT32 above 32 GB.

**macOS**: in Disk Utility, erase with format "MS-DOS" and scheme "Master Boot Record".

**Stick larger than 32 GB**: it must be partitioned by hand so the first partition is 32 GB or less and FAT32.

(source: [Retro Games, using usb sticks](https://retrogames.biz/support/thespectrum/faq/using-usb-sticks/))

**Easier route**: Retro Games publishes ready-made stick images. Write one to the stick with a tool such as Balena Etcher and the format is right (source: [Retro Games, disk image](https://retrogames.biz/support/thespectrum/disk-image/)).

Retro32 reports using 64 GB sticks without trouble (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §What size USB stick does it support). That does not contradict the rules above if the stick's first partition is within the limit, but they do not say how theirs was prepared.

## Not all my files show up

The file browser stops after a set number of files in one folder. Retro Games confirms there is a limit but gives no number (source: [Retro Games, file limit](https://retrogames.biz/support/thespectrum/faq/file-limit/)). Retro32 and Old Machinery both put it at **256 files per folder** (source: [Retro32](https://www.retro32.com/the-spectrum/221120247846-the-spectrum-faq-games-downloads-manuals-common-issues), §How to load and play games from USB; [Old Machinery](http://oldmachinery.blogspot.com/2024/12/retro-games-ltd-spectrum.html)).

Fix: split files across folders, for example A, B, C, or AA-AH, AI-AZ (source: [Retro Games, file limit](https://retrogames.biz/support/thespectrum/faq/file-limit/)).

## Which socket

- For firmware updates, use the single socket next to the HDMI port (source: [Retro Games, firmware upgrade](https://retrogames.biz/support/thespectrum/upgrade/)).
- Do not put the stick in a hub (source: [Retro Games, using usb hubs](https://retrogames.biz/support/thespectrum/faq/using-usb-hubs/)).

## Stick still not detected

- Check the format again; exFAT is the usual culprit.
- A stick can need more current than a 1 A charger leaves spare. Try a stronger supply (source: [Retro Games, using usb sticks](https://retrogames.biz/support/thespectrum/faq/using-usb-sticks/)). See [Power supply](power-supply.md).

## Folders The Spectrum looks for

| Path on the stick | Purpose |
| --- | --- |
| `/THESPECTRUM/roms/` | Replacement system ROMs. See [Custom system ROMs](custom-roms.md). |
| `/gamecontrollerdb.txt` | Controller button layouts. See [Controllers and joysticks](controllers-and-joysticks.md). |
| `/*.rup` in the root | Firmware update. See [Firmware updates](firmware-updates.md). |

Game files can go in any folders you like. See [Loading your own games](loading-your-own-games.md).

## Related pages

- [Loading your own games](loading-your-own-games.md)
- [Power supply](power-supply.md)
- [Troubleshooting](troubleshooting.md)
