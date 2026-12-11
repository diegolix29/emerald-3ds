# Repository Memory Log

## Session History

### 2026-12-10 — tester builder for the Cameras branch
- Problem: the CI `.3dsx`/`.smdh` said the pak was outdated. Cause: they are
  engine-only and need a pak of the same engine ABI; the old pak was from
  another build. CI cannot build the pak or the builder's recipe (needs the ROM).
- Decision: build the release (builder + payload) locally and let the user
  publish it on the fork. Never commit, push or publish without the user.
- Gotchas found on this PC:
  - `git` checks out `patches/*.patch` with CRLF (core.autocrlf=true), which
    makes `git apply` fail in bootstrap. Fix: strip CR from the working copies
    (the committed blobs are LF, so the content stays identical).
    `build/upstream/tools/apply_patches_manually.py` is an older partial
    workaround for the same problem; not needed any more.
  - MSYS2 at `C:\msys64` has no `/tmp`: set TMP/TEMP or gcc fails with
    "Cannot create temporary file".
  - pokeemerald's gbagfx/rsfont fail to build there (msys and ucrt64 headers
    mixed by pkg-config); reuse the identical prebuilt ones from
    `build/upstream/tools/`.
  - Release needs Python 3.13 + Pillow 12.3.0 (default python is 3.15).
  - Do not stop bootstrap mid-run: it leaves `build/upstream/.git/index.lock`.
- Built: `build/gba-elf/pokeemerald/pokeemerald.elf` (ROM sha1 matches).
