# Music Production Notes

A personal knowledge base documenting a Linux audio setup: **Garuda Linux (Arch) + REAPER + Wine/yabridge**. This is a **docs-only** repository — there is no code to build, test, or run.

The deliverables are two Markdown guides that record the **real installed state** on this machine (verified, not guessed):

- [`PLUGIN_INSTALL_GUIDE.md`](./PLUGIN_INSTALL_GUIDE.md) — REAPER plugin formats, the install process, and the **current inventory** of installed VST3 / LV2 / CLAP / VST2 (native + Windows-via-yabridge) plugins, REAPER extensions, ReaScripts, and SFZ sample libraries.
- [`PLUGIN_ACTIVATION_GUIDE.md`](./PLUGIN_ACTIVATION_GUIDE.md) — reproducible record of activating Native Instruments plugins (FM8, Kontakt 8, The Grandeur) under Wine + yabridge, including the PowerShell workaround that gets Native Access running under plain Wine.

These guides are the source of truth for the system's plugin state. Treat their "Current inventory" / "End-to-end state" tables as authoritative — they were written from verified installs.

## System at a glance

| Component | Value |
|---|---|
| OS | Garuda Linux (Arch-based) |
| DAW | REAPER (Linux native) |
| Wine | Staging, `WINEPREFIX=~/.wine` (win64) |
| Bridging | [yabridge](https://github.com/robbert-vdh/yabridge) + `yabridgectl` (5.1.1) |
| Plugin scan paths | `~/.vst;~/.vst3` (set in `reaper.ini`) |
| User plugin folders | `~/.vst3/`, `~/.lv2/`, `~/.clap/`, `~/.vst/` (+ yabridge shims under `~/.vst3/yabridge/` & `~/.vst/yabridge/`) |

## What's in the repo

| File | Purpose |
|---|---|
| `PLUGIN_INSTALL_GUIDE.md` | Plugin formats, install process, and current inventory (the source of truth for what's installed). |
| `PLUGIN_ACTIVATION_GUIDE.md` | Step-by-step NI activation under Wine + yabridge. |
| `AGENTS.md` | Guidance for OpenCode sessions working in this repo. |
| `.gitignore` | Whitelist-style — ignores everything, re-allows only `*.md` + `.engram/`. See below. |
| `.engram/config.json` | [Engram](https://github.com/engram-projects/engram) project marker (Engram's DB lives globally at `~/.engram/engram.db`, not in this repo). |

## What's **not** in the repo (and why)

The working tree also contains installer `.exe`s, `.deb`s, `.zip`/`.tar.*` archives, extracted plugin bundles (`Dexed/`, `sforzando/`, `VitalInstaller/`, …), SFZ sample libraries (`sfz-libraries/`), `.vkeyfile`s, and `.vitalbank`s. **All of these are intentionally untracked.**

The `.gitignore` is a **whitelist**: it ignores everything by default, then re-allows only `*.md` and `.engram/`, with heavy directories excluded last so nothing inside them can sneak in. Consequences:

- `git add -A` is safe — it will only ever stage `.md`/`.engram` files. No binary, archive, sample library, or key file can be committed.
- Never `git add -f` a binary, installer, SFZ library, or `.vkeyfile`. That's the one thing this repo is explicitly set up to prevent.

## Working in this repo

- **Editing the guides:** bump the "Last updated" date at the top of `PLUGIN_INSTALL_GUIDE.md` whenever you change its inventory or process. Verify claims against the machine before writing them — these guides reflect verified reality, not speculation.
- **Adding/removing a plugin:** update the matching format table in the "Current inventory" section, and the install-process example if the method is non-standard (e.g. sforzando's Aria engine dependency, Kontakt 8's MSI-patched install, yabridge bridging).
- **OpenCode / AI sessions:** see [`AGENTS.md`](./AGENTS.md) for the full set of session conventions (what's tracked, how `.gitignore` behaves, Engram, editing rules).

## License

Personal notes — no license granted. Not intended for redistribution.