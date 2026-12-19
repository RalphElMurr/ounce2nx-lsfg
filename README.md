# LSFG frame generation for Ounce2NX 0.1.6

A patch that adds Lossless Scaling frame generation (LSFG) to the [Ounce2NX](https://github.com/traumzip/Ounce2NX) runtime, with an on-screen frame counter.

**Experimental.** Tried on one Switch 1, with Pokopia and Donkey Kong Bananza. It can crash a game.

This repository holds no game files, no Lossless Scaling files and no shader cache. **You need your own copy of Lossless Scaling.**

## What you need

- A modded Switch with your games already running through Ounce2NX **0.1.6**
- Your own [Lossless Scaling](https://store.steampowered.com/app/993090/Lossless_Scaling/) (Steam), for its `Lossless.dll`
- The Ounce2NX 0.1.6 source folder. The desktop app's toolkit folder works and already includes the shader tools
- Docker, or devkitPro with devkitA64, libnx, deko3d and uam
- Node.js, to make the shader cache

## 1. Apply the patch

In the Ounce2NX 0.1.6 folder:

```sh
git apply path/to/ounce2nx-v0.1.6-lsfg.patch
```

## 2. Build the runtime

With Docker (PowerShell or bash):

```sh
docker run --rm -v "${PWD}:/src" -w /src devkitpro/devkita64 make -C app FRONT=game
```

Or with devkitPro installed: `make -C app FRONT=game`

The result is `build/o2n-game.nso`.

The build needs `external/bin/o2n-uam`. Without it the build still works, but Ounce2NX's upscalers are turned off. The toolkit folder has it; otherwise run `make shader-tools` first (see Ounce2NX's `docs/building.md`).

## 3. Make the shader cache from your own Lossless.dll

The converter comes from [blacklight_reswitch](https://github.com/lemasterxar5/blacklight_reswitch) (tested at commit `1ffb5a8`):

```sh
git clone https://github.com/lemasterxar5/blacklight_reswitch
cd blacklight_reswitch
node tools/lsfg_prepare.mjs installer/wasm/lsfgprep-bundle.js "C:/Program Files (x86)/Steam/steamapps/common/Lossless Scaling/Lossless.dll" lsfg-cache
```

The converter is a prebuilt third-party bundle. If you don't want to run it directly on your PC, run it in a container with no network access.

You should get `lsfg-cache/Performance` and `lsfg-cache/Quality`, 26 files each. Copy both folders to the SD card:

```
sd:/config/lsfg/Cache/Deko3D/Performance/
sd:/config/lsfg/Cache/Deko3D/Quality/
```

If it says `shader_set_unknown`, your `Lossless.dll` is a version it doesn't know. Update Lossless Scaling in Steam and try again.

## 4. Install

Close the game. For each game:

1. Find its title ID: the `title_id` line in `sd:/switch/ounce2nx/games/<game>/game.ini`.
2. Copy `build/o2n-game.nso` to `sd:/atmosphere/contents/<title id without 0x>/exefs/` and name it `main` (no extension). If a `main` is already there, rename it first to keep it.

**To undo:** rename or remove that `main` file.

## Using it

Frame generation starts off. Press **ZL + ZR + left stick click** to cycle:

| Marks on the counter | Mode | Real fps cap | Shown |
| --- | --- | --- | --- |
| none | off | game's own | |
| 1 | 30→60 | 30 | 60 |
| 2 | 25→50 | 25 | 50 |
| 3 | 20→40 | 20 | 40 |

The counter shows **green**: pictures sent to the screen a second, and **white**: frames the game really rendered. Input responds at the white rate.

To start in a mode, put `30`, `25` or `20` in a file named `lsfg.txt` in the game's folder.

## What to expect

- **30→60 is the one to try first.** On the test Switch, Bananza held 30 real and 60 shown in lighter places and dropped to about 19–29 real in heavier ones. Pokopia was at about 23–24 real.
- Frame generation itself took about 4 ms of GPU time in Bananza and 4–6 ms in Pokopia.
- **25→50 and 20→40 can slow a game down** if it moves a fixed step each frame. Bananza with **Hold 30 fps** does. Setting **Frame rate mode: Game's choice** in the Ounce2NX settings app gave normal speed in 20→40 on the test Switch (25→50 was not checked with it).
- Fast motion and the HUD can warp or smear.

## Credits and license

GPL-3.0-or-later (see `LICENSE`).

- lsfg-deko3d by PalindromicBreadLoaf (GPL-3.0-or-later), included in the patch under `third_party/lsfg-deko3d`, taken from NaGaa95/Cemu-nx by way of blacklight_reswitch
- The generator class comes from [blacklight_reswitch](https://github.com/lemasterxar5/blacklight_reswitch), after colosia-nx and Cemu-nx
- [Ounce2NX](https://github.com/traumzip/Ounce2NX) is MIT licensed, by its contributors
- Lossless Scaling and LSFG belong to their authors. Buy it on Steam.
