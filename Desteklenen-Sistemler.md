[English](Supported-Systems) · **Türkçe**

# Desteklenen Sistemler

| Sistem | Dosya türleri | Çekirdek | Çekirdek lisansı | BIOS |
|---|---|---|---|---|
| NES / Famicom | `.nes .fds .unf` | FCEUmm | GPLv2 | yalnızca FDS: `disksys.rom` |
| SNES / Super Famicom | `.sfc .smc` | Snes9x | ticari olmayan kullanım | — |
| Game Boy | `.gb` | Gambatte | GPLv2 | — |
| Game Boy Color | `.gbc` | Gambatte | GPLv2 | — |
| Game Boy Advance | `.gba` (GBA klasöründe `.bin`) | mGBA | MPL 2.0 | isteğe bağlı |
| Sega Mega Drive / Genesis | `.md .gen .smd` (Mega Drive klasöründe `.bin`) | Genesis Plus GX | ticari olmayan kullanım | — |
| Sega Master System | `.sms` | Genesis Plus GX | ticari olmayan kullanım | — |
| Sega Game Gear | `.gg` | Genesis Plus GX | ticari olmayan kullanım | — |
| PC Engine / TurboGrafx-16 | `.pce` | Beetle PCE Fast | GPLv2 | — |
| Atari 2600 | `.a26` (Atari klasöründe `.bin`) | Stella | GPLv2 | — |
| Neo Geo Pocket / Color | `.ngp .ngc` | Beetle NeoPop | GPLv2 | — |
| PlayStation | `.cue .chd .pbp` | PCSX ReARMed | GPLv2 | **gerekli**, örn. `scph5501.bin` |
| Arcade | Arcade / FBNeo / MAME klasöründe `.zip` | FBNeo | ticari olmayan kullanım | bazı oyunlar |
| Nintendo DS | `.nds` | melonDS DS | GPLv3 | isteğe bağlı (yerleşik ücretsiz BIOS) |
| Virtual Boy | `.vb .vboy` | Beetle VB | GPLv2 | — |
| Sega 32X | `.32x` | PicoDrive | ticari olmayan kullanım | — |
| Atari 7800 | `.a78` | ProSystem | GPLv2 | — |
| Atari Lynx | `.lnx` | Handy | zlib | isteğe bağlı: `lynxboot.img` |
| WonderSwan / Color | `.ws .wsc` | Beetle WonderSwan | GPLv2 | — |
| SG-1000 | `.sg` | Genesis Plus GX | ticari olmayan | — |
| Vectrex | `.vec` | VecX | GPLv3 | — (içinde) |
| Pokémon Mini | `.min` | PokeMini | GPLv3 | isteğe bağlı (ücretsiz BIOS içinde) |
| Game & Watch | `.mgw` | Game & Watch (gw) | zlib | — |
| Watara Supervision | `.sv` | Potator | kamu malı | — |
| TIC-80 | `.tic` | TIC-80 | MIT | — |
| DOOM | `.wad` (Freedoom, `DOOM1.WAD`, kendi `DOOM.WAD`/`DOOM2.WAD`'ınız) | PrBoom | GPLv2 | `prboom.wad` (çekirdekle birlikte iner) |
| Cave Story | `Doukutsu.exe`'nin bulunduğu klasör | NXEngine | GPLv3 | — |
| Quake | `id1/pak0.pak` | TyrQuake | GPLv2 | — |
| Rick Dangerous | Rick klasöründe `.zip` | xrick | GPL | — |
| Dinothawr | Dinothawr klasöründe `.game` | Dinothawr | GPLv3 | — |
| Jump 'n Bump | Jump 'n Bump klasöründe `.dat` | Jump 'n Bump | GPLv2 | — |
| Super Bros War | Super Bros War klasöründe `.game` | Super Bros War | GPLv2 | — |
| Arduboy | Arduboy klasöründe `.hex` | Arduous | GPLv3 | — |
| CHIP-8 | `.ch8 .sc8 .xo8` | JAXE | MIT | — |
| Uzebox | `.uze` | Uzem | GPLv3 | — |
| LowRes NX | `.nx` | LowRes NX | zlib | — |
| MicroW8 | `.uw8` | MicroW8 | Unlicense | — |
| Sega CD / Mega CD | Sega CD klasöründe `.cue .chd .iso` | Genesis Plus GX | ticari olmayan | **gerekli**: `bios_CD_U.bin`, `bios_CD_E.bin` ya da `bios_CD_J.bin` |
| PC Engine CD | PC Engine CD klasöründe `.cue .chd .ccd` | Beetle PCE Fast | GPLv2 | **gerekli**: `syscard3.pce` |
| ColecoVision | `.col .cv` (Coleco klasöründe `.rom .bin`) | Gearcoleco | GPLv3 | **gerekli**: `colecovision.rom` |
| Intellivision | `.int` (Intellivision klasöründe `.bin .rom`) | FreeIntv | GPLv3 | **gerekli**: `exec.bin` ve `grom.bin` |
| Atari 5200 | `.a52` (5200 klasöründe `.bin`) | a5200 | GPLv2 | isteğe bağlı: `5200.rom` |
| Odyssey² / Videopac | Odyssey2 klasöründe `.bin` | O2EM | Artistic | **gerekli**: `o2rom.bin` (ya da `c52.bin`, `g7400.bin`, `jopac.bin`) |

## Çekirdekler hakkında

**Çekirdek**, tek bir sistemin emülatörüdür; [libretro](https://www.libretro.com/) topluluğunun yaptığı ayrı bir kütüphanedir. RedoX Gaming çekirdekleri pakete koymaz: bir sistemde ilk kez oyun başlattığınızda doğru çekirdek `buildbot.libretro.com`'dan indirilir ve `cores/` klasöründe saklanır. Her çekirdek kendi lisansını korur. "Ticari olmayan kullanım" lisanslı çekirdekler, RedoX Gaming gibi ücretsiz bir uygulamada serbestçe kullanılabilir.

## BIOS dosyaları

BIOS dosyaları kendi konsolunuzdan gelir. Onları [veri klasöründeki](Kurulum#verileriniz-nerede) `system/` klasörüne koyun. RedoX Gaming asla BIOS indirmez. Bilinen bir BIOS dosyası içeren bir klasör eklediğinizde (ör. USB bellekte) dosya otomatik olarak `system/`'e kopyalanır. BIOS'u eksik bir oyunu açınca eklenmesi gereken dosyanın adı gösterilir.

## (Henüz) desteklenmeyenler

Çekirdekleri donanımsal 3B çizim isteyen sistemler (Nintendo 64, PSP, Dreamcast, Vircon32…) libretro host'ta ek çalışma gerektirir ve henüz desteklenmiyor.

## Nintendo DS

İki ekran üst üste gösterilir. Alttaki dokunmatik ekrandır: fareyle tıklayın ya da telefon / tablette parmağınızla dokunun. TV kumandası ya da gamepad ile henüz dokunulamıyor; dokunmatik ekran isteyen oyunlar bu şekilde oynanamaz. melonDS DS ücretsiz bir BIOS ile gelir, BIOS dosyası gerekmez; `system/` içinde gerçek DS BIOS / firmware dosyaları varsa onlar kullanılır. DS emülasyonu ağırdır: yavaş Android TV kutularında bazı oyunlar tam hızın altında çalışabilir.
