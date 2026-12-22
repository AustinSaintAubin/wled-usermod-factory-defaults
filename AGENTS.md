# Agent working notes — Factory Defaults (WLED usermod)

Operational knowledge for AI agents / contributors. End-user docs live in
[readme.md](readme.md); don't duplicate them here.

## What this is

An **out-of-tree WLED usermod** that embeds a snapshot (`cfg.json`, `presets.json` and an
archive of other files such as GIFs) at build time and unpacks it on the first boot after a
fresh flash or factory reset, then restarts once. Firmware: `usermod_factory_defaults.cpp`.
Build-time cleaning, compression, size report and embedding: `tools/embed_defaults.py`
(library.json `extraScript`). MIT licensed. Sibling repos:
`wled-usermod-word-clock-fx-16x16`, `wled-usermod-auto-brightness`.

## Key identifiers — DO NOT rename

| Identifier | Value |
|---|---|
| C++ class | `FactoryDefaultsUsermod` |
| Info-panel key | `Factory defaults` |
| Project options | `custom_factory_defaults_cfg`, `custom_factory_defaults_presets`, `custom_factory_defaults_archive`, `custom_factory_defaults_strip` |
| Generated header | `$BUILD_DIR/factory_defaults/factory_defaults.generated.h` (macros `FD_*`, table `FD_FILES[]` of `FdFile`) |
| `library.json` name | `wled-usermod-factory-defaults`: keep the `wled-` prefix **and** match the repo name |

`library.json` must keep `"build": { "libArchive": false }` or `REGISTER_USERMOD()` won't link.

## Invariants (read before changing setup())

- **First-boot detection** relies on WLED's boot order: `deserializeConfigFromFS()` runs
  before `userSetup()`, and `serializeConfigToFS()` only runs after it (WLED `wled.cpp`,
  `WLED::setup()`). If WLED ever writes cfg.json before usermod setup, detection breaks.
  Re-check this on WLED upgrades.
- **The restart must happen inside setup()**: the post-setup save would otherwise overwrite
  the snapshot with in-memory defaults.
- **Unpack order is fixed**: archive files, then presets.json, then **cfg.json last**, so
  "cfg.json exists" keeps meaning "done". `build_entries()` emits that order; `unpack()`
  walks `FD_FILES[]` in order.
- **No reboot loop**: restart only after every file was written *and* verified (byte count +
  CRC-32 against the build's `zlib.crc32`). A bad file is deleted, and there's no restart.
- **Write to `/fd.tmp`, then rename**: LittleFS creates the entry at `open()`, so a reset in
  the middle of a direct write leaves a short file that the retry would skip as existing
  (seen on hardware when a serial reset hit the first boot). The atomic rename means a file
  at its final name is always complete, and cfg.json only appears once everything is done.
- **Never overwrite user data**: an existing file is skipped, and presets.json is written
  only over WLED's `{"0":{}}` stub. WLED itself renames a corrupt cfg.json and boots without
  one, and the user's presets and files must survive that.
- **No cfg.json in the snapshot**: `serializeConfigToFS()` saves the build-flag defaults
  before the restart, or the unpack would repeat on every boot (WLED writes cfg.json only on
  a settings change).
- **Memory**: deflate needs a `tinfl_decompressor` (~11 KB) and a 32 KB window, both
  `p_calloc`/`p_malloc`'d in `unpack()` and freed before it returns or restarts. Not on the
  stack: loopTask has 8 KB. Deflate entries are only emitted for `DEFLATE_MCUS` (ESP32,
  ESP32-S3, ROM `tinfl_decompress` verified); everything else is stored.
- **Size gate**: the build fails above `FS_MAX_PERCENT` (80%) of the FS partition found via
  `board_build.partitions`; on the device, `unpack()` checks free space first.
- The header lives in the per-env build dir because a `symlink://` library folder is shared
  between envs that embed different snapshots.

## Build & verify

There is no standalone build; it compiles inside a WLED checkout (assumed at `../WLED`):

1. `python3 tools/test_embed_defaults.py`. Optionally set `FD_TEST_CFG`/`FD_TEST_PRESETS`/
   `FD_TEST_ARCHIVE` to a real backup.
2. In `../WLED/platformio_override.ini`, add
   `wled-usermod-factory-defaults = symlink:///abs/path/to/this/repo` to an env's
   `custom_usermods`, plus the `custom_factory_defaults_*` options.
3. `pio run -d ../WLED -e <env>`. Look for the `embed_defaults:` log lines (stripped keys,
   the size table and the filesystem percentage) and the mod in `.pio/build/<env>/firmware.map`.
4. On hardware, use a `-D WLED_DEBUG` build. After setup the usermod prints the live button
   table (gpio/type/macros) and `bootPreset`, and the seed/restart steps. Erase flash, upload,
   then check the log over two boots.

CI (`.github/workflows/build.yml`): runs the Python tests and the version-sync check, then
builds against WLED `main` and the latest release tag, with the fixture snapshot and with no
snapshot.

## Release process

Every change bumps the version: `FACTORY_DEFAULTS_VERSION` in the .cpp, `library.json`, and
the header of `examples/platformio_override.sample.ini`.
