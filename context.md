# Repository Context

## Overview
Emerald 3DS: a Nintendo 3DS port of pret/pokeemerald. This repository holds
only the port (`3ds_port/`), the patches to pokeemerald
(`patches/pokeemerald/`), the tools and the data builder (`builder/`). No ROM
content is ever committed or published: players build the data pack
(`emerald3ds.pak`) from their own ROM.

This checkout is the user's fork (`origin`). The point of the fork is to let
people test its branches (e.g. `Cameras`).

## Architecture
- `tools/bootstrap.py` clones pokeemerald at the commit pinned in
  `upstream.lock` into `build/upstream`, applies the patches, and copies
  `3ds_port/`, `tools/` and `builder/` into that tree. All building happens in
  `build/upstream`, not in the repo root.
- Two kinds of 3DSX:
  - `make` (dev build): ~36 MB, game data embedded in RomFS, ignores the pak.
    Enough to play a branch on your own console.
  - `make release` (engine only): needs an `emerald3ds.pak` with the same
    engine ABI, otherwise "The data pack does not match this release".
- The pak is built by the builder from a ROM plus a recipe
  (`payload/emerald3ds.recipe`). The recipe is tied to one engine ABI and is
  written from the ROM, so it can only be made on a machine that has the ROM.

## Dependencies
- devkitPro / devkitARM at `C:\devkitPro` (its MSYS2 shell runs the builds).
- Host compiler: MSYS2 UCRT64 at `C:\msys64\ucrt64\bin` (gcc + libpng).
- Python 3.13 (`%LOCALAPPDATA%\Programs\Python\Python313`) with Pillow 12.3.0
  and PyInstaller for releases (`upstream.lock [python]`); the default
  `python` on this PC is 3.15 and is refused by the release scripts.
- Original game ELF for the recipe: pret/pokeemerald + pret/agbcc at the
  commits in `upstream.lock`, built in `build/gba-elf/` (unpatched).

## Build Instructions
- Play a branch yourself: in `build/upstream/3ds_port`, `make -j8 PYTHON=python`,
  copy `emerald3ds.3dsx` to `SD:/3ds/emerald3ds/`.
- CI (`.github/workflows/ci.yml`) only builds and tests; its
  `emerald3ds-engine` artifact is engine-only and cannot be used without a
  matching pak. CI cannot make a builder (no ROM, and it must never get one).
- Builder for testers (docs/RELEASING.md), on this PC:
  1. `build/gba-elf/pokeemerald/pokeemerald.elf` (already built; its ROM
     matches sha1 f3ae0881...).
  2. In devkitPro's MSYS2 bash with `/c/msys64/ucrt64/bin` and devkitARM on
     PATH and TMP/TEMP set to a writable folder: `bootstrap.py`, then in
     `build/upstream`: `make tools`, `make generated`, then
     `tools/build_release.py --version <APP_VERSION> --rom baserom.gba
     --gba-elf build/gba-elf/pokeemerald/pokeemerald.elf --skip-cia --make "make -j8"`
     with Python 3.13. `--version` must equal `APP_VERSION` in
     `3ds_port/Makefile` (0.5.0).
  3. Output: `build/upstream/dist/` (Windows builder zip, web payload zip,
     3DSX, SHA256SUMS). The user publishes it on the fork themselves.
