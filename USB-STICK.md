# Your games stick

What goes where on the USB stick, for a Spectrum with [FogJaw OverSpec](README.md).
(With Retro Games' own firmware the rules are others: see [USB sticks](guide/usb-sticks.md) in the owner's guide.)

## In short

1. Format a stick as **FAT32 or exFAT**. NTFS does not work.
2. Make a folder **`Games`** on it, and in that the folders **`Classic`** and **`Next`**.
3. Copy your games in, and plug the stick into the Spectrum.

That is all most people need. FogJaw looks through the stick each time you plug it in and each time the Spectrum starts, and puts what is new on the shelf.
The rest of the folders are for extras: make the ones you want.

## The whole stick

```text
Games/
├── Classic/
│   ├── M/
│   │   ├── Manic Miner.tzx
│   │   └── Manic Miner.scr
│   ├── Head over Heels.dsk
│   ├── Starstrike.m3u
│   └── Tape parts/
│       ├── .spectrum-parts
│       ├── Starstrike side A.tzx
│       └── Starstrike side B.tzx
├── Next/
│   └── Warhawk/
│       ├── warhawk.nex
│       └── (the game's other files)
├── NXC/
│   └── Cookie/
│       └── Cookie.nxc
└── Inbox/
    └── something I just downloaded.zip
THESPECTRUM/
├── ROMs/
│   └── trdos.rom
├── NextZXOS/
│   └── TBBLUE.FW, dot, machines, nextzxos, sys
├── Updates/
│   ├── fogjaw-2.5.fwu
│   └── nxc-main.zip
└── Stock Backup/
    └── your backup's .img, .img.sha256 and .img.unit
gamecontrollerdb.txt
```

## Games

### `Games/Classic`: 48K, 128K and +3 games

| Kind | Files |
|---|---|
| Tapes | `.tap` `.tzx` `.pzx` `.csw` |
| Snapshots | `.z80` `.sna` `.szx` `.sp` `.slt` |
| +3 disks | `.dsk` |
| TR-DOS disks | `.trd` `.scl` (they need `trdos.rom`, [below](#thespectrum-extras-and-fogjaws-own-files)) |
| Timex cartridges | `.dck` |
| Several tapes as one game | `.m3u`, [below](#a-game-on-several-tapes) |

- **Folders are up to you.** A folder for each letter keeps a big collection tidy; the shelf sorts by name either way.
- **The file's name is the name on the shelf,** so `Manic Miner.tzx` shows as Manic Miner.
- **A picture for the shelf:** put the game's loading screen beside it, with the same name and the ending `.scr` (`Manic Miner.scr`, 6,912 bytes).
- **Unpack ZIPs first.** A game in a ZIP is not put on the shelf. The [Inbox](#gamesinbox-not-sorted-yet) can play one.

### A game on several tapes

Make a text file ending in `.m3u` with the tapes' names in it, one on a line, in order. `Starstrike.m3u`:

```text
Tape parts/Starstrike side A.tzx
Tape parts/Starstrike side B.tzx
```

The Spectrum plays them as one tape (`.tap` and `.tzx`). If a game asks for a tape again, the pause menu's Tape row winds to it.

To keep the single tapes off the shelf, put them in a folder called `Tape parts` beside the playlist, with an empty file named `.spectrum-parts` in it.

### `Games/Next`: Spectrum Next games

**Give each game a folder of its own, with all the files it came with.** The folder's name is the name on the shelf.

- A folder with a `.nex` in it starts from that.
- A folder without one (a NextBASIC program, a `.tap` or a `.snx`) is started through NextZXOS, which you [add once](README.md#adding-nextzxos). FogJaw picks the file that
  starts it: the one named like the folder, or `run`, `autoexec`, `main`, `loader` and the like.
- Games with a Raspberry Pi half go in the same way. [Which ones run](README.md#next-games-with-a-program-for-the-raspberry-pi).
- What you fetch with GetIt goes into `Games/Next/GetIt` by itself.

### `Games/NXC`: colour versions of Classic games

FogJaw fills this folder. Update NXC, online or from the stick, puts the patches here and builds the games you own. `WAITING.txt` lists those whose original is not on the stick. [How](README.md#nxc-and-nexclash-patches).
A patch of your own goes in a folder of its own, as a `.nxc` file. Some patches have painted pictures as well, in a `.nxb` file with the same name: keep it beside the `.nxc`.
The `.nfo` beside a patch lists the exact files of the game it takes. [When a patch waits though you have its game](README.md#nxc-and-nexclash-patches).

### `Games/Inbox`: not sorted yet

For a quick try. What is here is not on the shelf: it is listed in **Browse > USB Inbox**, and plays from there.

- The same files as above, and a ZIP with one game in it, up to 8 MB.
- Straight in the folder: folders inside it are not looked into.
- What you download with Browse ZX-Art or Homebrew Games arrives here. To put it on the shelf, move it to `Games/Classic`.
- A game you send from your phone plays at once and is not kept on the stick.

## `THESPECTRUM`: extras, and FogJaw's own files

FogJaw makes this folder the first time it sees your games. You add to it only for these:

| Put here | What for |
|---|---|
| `ROMs/trdos.rom` | TR-DOS disks: your own copy of the TR-DOS ROM, 16,384 bytes |
| `NextZXOS/` | Your copy of [NextZXOS](README.md#adding-nextzxos), for titles that need it |
| `Updates/fogjaw-2.5.fwu` | An [update](https://github.com/jattree/fogjaw-overspec/releases/latest) without internet: System > Software Updates > Update FogJaw from USB |
| `Updates/nxc-main.zip` | New NXC patches without internet, the ZIP as it is: Update NXC from USB |
| `Stock Backup/` | The backup of your own Spectrum's firmware, all three files, for [going back to stock](README.md#going-back-to-stock) |
| `bench.pub` | For SSH: your public key (Ed25519). Then System > Advanced > SSH Keys |

**Leave the rest alone.** `library.sqlite3` is the list of your games, and the other `.sqlite3` files, where you have them, are pictures and previews. FogJaw keeps them up to date itself.

`gamecontrollerdb.txt`, at the top of the stick, is optional: the [community's list of controllers](https://github.com/mdqinc/SDL_GameControllerDB), for a pad FogJaw does not know.
Settings > Controller Setup does the same by hand.

## Good to know

- **Before you pull the stick out:** System > Safely Eject USB.
- **Move games between folders as you like.** A game that moves keeps its cover, saves and favourites. Move its `.scr` with it.
  If you rename the game's file itself, it counts as a new game.
- **Your saves are in the Spectrum,** not on the stick. System > Back Up Profile to USB writes saves, favourites and settings to `THESPECTRUM/FogJaw-Profile.tar.gz`,
  and Restore Profile from USB puts them back.
- **A game does not show up?** It has to be somewhere in `Games`, but not in `Inbox`, and unpacked. Browse > Check for New Games looks again.
- **Two partitions, or two sticks?** The one with a `Games` folder is used.
