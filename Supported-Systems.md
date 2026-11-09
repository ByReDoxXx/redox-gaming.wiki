**English** · [Türkçe](Desteklenen-Sistemler)

# Supported Systems

| System | File types | Core | Core license | BIOS |
|---|---|---|---|---|
| NES / Famicom | `.nes .fds .unf` | FCEUmm | GPLv2 | FDS only: `disksys.rom` |
| SNES / Super Famicom | `.sfc .smc` | Snes9x | non-commercial | — |
| Game Boy | `.gb` | Gambatte | GPLv2 | — |
| Game Boy Color | `.gbc` | Gambatte | GPLv2 | — |
| Game Boy Advance | `.gba` (`.bin` in a GBA folder) | mGBA | MPL 2.0 | optional |
| Sega Mega Drive / Genesis | `.md .gen .smd` (`.bin` in a Mega Drive folder) | Genesis Plus GX | non-commercial | — |
| Sega Master System | `.sms` | Genesis Plus GX | non-commercial | — |
| Sega Game Gear | `.gg` | Genesis Plus GX | non-commercial | — |
| PC Engine / TurboGrafx-16 | `.pce` | Beetle PCE Fast | GPLv2 | — |
| Atari 2600 | `.a26` (`.bin` in an Atari folder) | Stella | GPLv2 | — |
| Neo Geo Pocket / Color | `.ngp .ngc` | Beetle NeoPop | GPLv2 | — |
| PlayStation | `.cue .chd .pbp` | PCSX ReARMed | GPLv2 | **required**, e.g. `scph5501.bin` |
| Arcade | `.zip` in an Arcade / FBNeo / MAME folder | FBNeo | non-commercial | some games |
| Nintendo DS | `.nds` | melonDS DS | GPLv3 | optional (built-in free BIOS) |
| Virtual Boy | `.vb .vboy` | Beetle VB | GPLv2 | — |
| Sega 32X | `.32x` | PicoDrive | non-commercial | — |
| Atari 7800 | `.a78` | ProSystem | GPLv2 | — |
| Atari Lynx | `.lnx` | Handy | zlib | optional: `lynxboot.img` |
| WonderSwan / Color | `.ws .wsc` | Beetle WonderSwan | GPLv2 | — |
| SG-1000 | `.sg` | Genesis Plus GX | non-commercial | — |
| Vectrex | `.vec` | VecX | GPLv3 | — (built in) |
| Pokémon Mini | `.min` | PokeMini | GPLv3 | optional (free BIOS built in) |
| Game & Watch | `.mgw` | Game & Watch (gw) | zlib | — |
| Watara Supervision | `.sv` | Potator | public domain | — |
| TIC-80 | `.tic` | TIC-80 | MIT | — |
| DOOM | `.wad` (Freedoom, `DOOM1.WAD`, your own `DOOM.WAD`/`DOOM2.WAD`) | PrBoom | GPLv2 | `prboom.wad` (downloaded with the core) |
| Cave Story | the folder that holds `Doukutsu.exe` | NXEngine | GPLv3 | — |
| Quake | `id1/pak0.pak` | TyrQuake | GPLv2 | — |
| Rick Dangerous | `.zip` in a Rick folder | xrick | GPL | — |
| Dinothawr | `.game` in a Dinothawr folder | Dinothawr | GPLv3 | — |
| Jump 'n Bump | `.dat` in a Jump 'n Bump folder | Jump 'n Bump | GPLv2 | — |
| Super Bros War | `.game` in a Super Bros War folder | Super Bros War | GPLv2 | — |
| Arduboy | `.hex` in an Arduboy folder | Arduous | GPLv3 | — |
| CHIP-8 | `.ch8 .sc8 .xo8` | JAXE | MIT | — |
| Uzebox | `.uze` | Uzem | GPLv3 | — |
| LowRes NX | `.nx` | LowRes NX | zlib | — |
| MicroW8 | `.uw8` | MicroW8 | Unlicense | — |
| Sega CD / Mega CD | `.cue .chd .iso` in a Sega CD folder | Genesis Plus GX | non-commercial | **required**: `bios_CD_U.bin`, `bios_CD_E.bin` or `bios_CD_J.bin` |
| PC Engine CD | `.cue .chd .ccd` in a PC Engine CD folder | Beetle PCE Fast | GPLv2 | **required**: `syscard3.pce` |
| ColecoVision | `.col .cv` (`.rom .bin` in a Coleco folder) | Gearcoleco | GPLv3 | **required**: `colecovision.rom` |
| Intellivision | `.int` (`.bin .rom` in an Intellivision folder) | FreeIntv | GPLv3 | **required**: `exec.bin` and `grom.bin` |
| Atari 5200 | `.a52` (`.bin` in a 5200 folder) | a5200 | GPLv2 | optional: `5200.rom` |
| Odyssey² / Videopac | `.bin` in an Odyssey2 folder | O2EM | Artistic | **required**: `o2rom.bin` (or `c52.bin`, `g7400.bin`, `jopac.bin`) |

## About cores

A **core** is the emulator for one system, a separate library made by the [libretro](https://www.libretro.com/) community. RedoX Gaming does not bundle cores: the right one is downloaded from `buildbot.libretro.com` the first time you start a game on that system, and kept in the `cores/` folder. Each core keeps its own license. "Non-commercial" cores may be used freely in a free app like RedoX Gaming.

## BIOS files

BIOS files come from your own console. Put them in `system/` inside the [data folder](Installation#where-your-data-is). RedoX Gaming never downloads BIOS files. When you add a folder that contains a known BIOS file (for example on a USB stick), it is copied to `system/` automatically. Starting a game whose BIOS is missing shows the file name to add.

## Not supported (yet)

Systems whose cores need hardware 3D rendering (Nintendo 64, PSP, Dreamcast, Vircon32…) need extra work in the libretro host and are not supported yet.

## Nintendo DS

Both screens are shown one above the other. The lower one is the touch screen: click it with the mouse, or touch it on a phone or tablet. With a TV remote or a gamepad there is no way to touch it yet, so games that need the touch screen cannot be played that way. melonDS DS brings a free BIOS, so no BIOS files are needed; real DS BIOS / firmware files in `system/` are used when present. DS emulation is heavy: on slow Android TV boxes some games may run below full speed.
