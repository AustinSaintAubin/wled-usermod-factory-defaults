# Factory Defaults (WLED usermod)

Makes a WLED device come up **fully set up** after a fresh flash or a factory reset,
instead of as a stock 30-LED WLED. At build time it embeds a snapshot of a tuned device:
its `cfg.json`, its `presets.json`, and an archive of any other files it needs (GIFs for the
Image effect, palettes, ledmaps, …). On the first boot with an empty filesystem it unpacks
them and restarts once.

Restored:
- LED outputs and the 2D matrix
- buttons and their presets
- boot preset
- timers
- usermod settings
- all presets and playlists
- every file in the archive (e.g. the GIFs your presets play)

## How it works

- WLED reads `/cfg.json` *before* usermods start and only writes it *after*. So when this
  usermod's `setup()` finds no `/cfg.json`, the filesystem is fresh: just flashed with an
  erase, or wiped by a factory reset (Security page, or holding button 0 for >10 s).
- On a fresh filesystem it first checks there is enough free space (and, for compressed
  files, about 43 KB of free heap), then writes, in this order:
  1. the archive files, skipping any file that already exists
  2. `presets.json`, but only if it holds no presets yet
  3. `cfg.json` last, so its presence means "done"

  Every file is written to a temporary file, checked (size and CRC-32) and only then renamed
  into place, so a power cut mid-unpack never leaves a half-written file behind; a bad file
  stops the unpack. Then the device restarts, and the second boot is a normal WLED boot from
  those files.
- With no `cfg.json` in the snapshot, it saves WLED's current defaults (including your build
  flags, see below) as `cfg.json` instead, so the unpack doesn't repeat on every boot.
- On every other boot it does nothing. If a write fails, the device just runs WLED's
  defaults; it doesn't restart, so it can't get stuck in a reboot loop. Files written before
  the failure stay, and the next boot tries the rest again.
- The Info page shows a `Factory defaults` line:
  - `applied at last boot (N files)`: the snapshot was just unpacked
  - `standing by`: a config already exists, so nothing was done
  - `write failed`, `not enough filesystem space`, `not enough memory to unpack`
  - It also shows the snapshot's id and sizes.

## Taking a snapshot

1. Set up one device the way you want every reset to look.
2. *Config → Security & Updates → Backup & Restore*: **Backup configuration** (`cfg.json`)
   and **Backup presets** (`presets.json`).
3. Put every other file the device needs (GIFs, `palette0.json`, `ledmap.json`, …) in a
   folder, or a `.zip` / `.tar.gz` of it.
4. Point the build at them (see [examples/platformio_override.sample.ini](examples/platformio_override.sample.ini)):

```ini
custom_usermods =
  https://github.com/AustinSaintAubin/wled-usermod-factory-defaults.git#main
custom_factory_defaults_cfg     = factory-defaults/my_clock/cfg.json
custom_factory_defaults_presets = factory-defaults/my_clock/presets.json
custom_factory_defaults_archive = factory-defaults/my_clock/files
custom_factory_defaults_strip =
  if.mqtt.broker
  if.mqtt.user
```

Every option is optional and per build env, so each board can carry its own snapshot. Pins
differ between boards: a snapshot taken from an ESP32-S3 won't drive LEDs on a classic ESP32.

The snapshot is regenerated on every build (and build + upload) from these files: export a
new backup over the old one, build, and the new firmware carries it. A device that is already
set up keeps its own settings; only an erase or a factory reset unpacks the new snapshot.

### Archive rules

- Everything is unpacked into the **filesystem root** (the Image effect opens `/` + the
  segment name, and WLED's file editor only lists the root), so file names must be unique.
  Sub-folders in the archive are flattened.
- The build fails on: duplicate names, names over 62 characters, `wsec.json`, and
  `cfg.json` / `presets.json` / `wled_cfg*` / `wled_presets*` (use their own options).
- Skipped with a log line: hidden files, `__MACOSX`, `bkp.*`, `version-info.json`.
- Archives are read in memory, never extracted on the build machine; links are ignored.

## Build flags vs. the snapshot

WLED's hardware build flags (`DATA_PINS`, `PIXEL_COUNTS`, `LED_TYPES`, `BTNPIN`, `BTNTYPE`,
`I2CSDAPIN`, …) work without this usermod: WLED uses them whenever there is no `cfg.json`.
With the usermod, the first boot starts on those flags, then the snapshot's `cfg.json` is
written and wins for **every key it contains**; a key it doesn't contain keeps the flag's
value. To make a flag win, strip its key (e.g. `hw.if.i2c-pin`). Compile-time switches
(`WLED_DISABLE_*`, `WLED_ENABLE_*`) can't be changed by a snapshot.

## What gets removed

The build cleans the cfg snapshot and prints every key it removes:

| Removed | Why |
|---|---|
| `id.mdns`, `id.name` | every device keeps its own unique `wled-XXXXXX` name |
| `if.mqtt.cid`, `if.mqtt.topics.device` | MQTT client id and device topic come from the source device's MAC |
| `nw.ins`, `nw.dns`, `ap.ssid`, `ap.pskl` | WiFi networks (SSID, BSSID, static IP), DNS, the access point's name |
| `nw.linked_remote` | ESP-NOW remotes paired with the source device |
| `if.ntp.lt`, `if.ntp.ln` | location (latitude/longitude) |
| `um.*.place`, `um.*.latitude`, `um.*.longitude` | any usermod's own location, e.g. Word Clock FX's place (city/ZIP) and coordinates |
| `custom_factory_defaults_strip` paths | anything else, e.g. your MQTT broker and login |

- **Path syntax:** dot-separated, one per line. A part may be `*` (any key or array element),
  a glob such as `cb*` (keys starting with `cb`), or an array index (`hw.btn.ins.1.macros`).
- **Defaults:** a removed key falls back to WLED's default. Build flags such as `CLIENT_SSID`,
  `WLED_LAT` and `WLED_LON` still set it if you want a value baked in.
- **Passwords:** WLED keeps WiFi and other passwords in `wsec.json`, not in a backup. If a
  `psk` (password) key is still present after cleaning, **the build fails**, because it would
  be readable from the `.bin`.
- **Kept on purpose:** `vid`. WLED uses it to migrate settings from older versions.

## Size: will it fit?

Each file is stored raw-deflated where that makes it smaller (ESP32 and ESP32-S3, whose ROM
has the inflater) and as-is otherwise (ESP8266 and other chips). Every build prints a report
and checks the unpacked size against the env's filesystem partition, failing above 80%:

```text
embed_defaults:                files      raw B embedded B  blocks
embed_defaults: cfg.json           1       3908       1671       1
embed_defaults: presets.json       1      77016       3412      19
embed_defaults: archive files     32     121341      69974      48
embed_defaults: total             34     202265      75057      68
embed_defaults: unpacked ~296 KB of the 960 KB filesystem (31%, limit 80%)
```

That's a word clock with 92 presets and 32 GIFs: 75 KB in the firmware, about 296 KB on the
filesystem (the estimate counts whole 4 KB blocks plus directory metadata). PlatformIO's own
size check still guards the app partition. Run the same check without building:

```sh
python3 tools/embed_defaults.py --cfg cfg.json --presets presets.json --archive files/ \
    --partitions ../WLED/tools/WLED_ESP32_4MB_1MB_FS.csv [--print-cfg]
```

## Testing

`python3 tools/test_embed_defaults.py` covers the build script: stripping and path syntax,
archive input (folder, zip, tar.gz) and name rules, compression round trip and CRC, size
estimate and partition parsing. To also check a real snapshot, set `FD_TEST_CFG`,
`FD_TEST_PRESETS` and `FD_TEST_ARCHIVE` to its files.

## License

MIT © Austin St. Aubin
