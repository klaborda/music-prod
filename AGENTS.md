# AGENTS.md

Guidance for OpenCode sessions working in this repo. This is a **docs-only** repository — there is no code to build, test, lint, or typecheck. Do not invent such commands.

## What this repo is

A personal knowledge base for a Linux audio setup: **Garuda Linux (Arch) + REAPER + Wine/yabridge**. The deliverables are two Markdown guides that document the real installed state on this machine:

- `PLUGIN_INSTALL_GUIDE.md` — REAPER plugin formats, install process, and the **current inventory** of installed VST3/LV2/CLAP/VST2 plugins, REAPER extensions, ReaScripts, and SFZ libraries.
- `PLUGIN_ACTIVATION_GUIDE.md` — reproducible record of activating Native Instruments plugins (FM8, Kontakt 8, The Grandeur) under Wine + yabridge.

These guides are the source of truth for the system's plugin state. Treat the "Current inventory" / "End-to-end state" tables as authoritative — they were written from verified installs, not guessed.

## The working tree is mostly NOT the repo

`git ls-files` shows only 4 tracked files (the two guides, `.gitignore`, `.engram/config.json`). Everything else in the directory — `Dexed/`, `VitalInstaller/`, `sfz-libraries/`, `*.iso`, `*.deb`, `*.exe`, `*.zip`, `*.vkeyfile`, `*.vitalbank`, the `*/install*/` dirs — is **download artifacts, extracted installers, and sample libraries**. They are intentionally untracked. Do not propose to commit, "clean up", or delete them unless asked.

## .gitignore is a whitelist — do not bypass it

The `.gitignore` ignores everything by default, then re-allows only `*.md`, `*.engram`, and `.engram/**`, then excludes heavy dirs last. Consequences:

- `git add -A` is safe — it will only ever stage `.md`/`.engram` files. No installer or binary can sneak in.
- If a new binary/library directory appears, append it to the "Explicitly excluded directories" block in `.gitignore` to keep it out explicitly (the whitelist already excludes loose files, but a new dir with a `.md` inside would otherwise be partially tracked).
- Never `git add -f` a binary, archive, SFZ library, `.vkeyfile`, or installer. That is the one thing this repo is explicitly set up to prevent.

## Engram

`.engram/config.json` is the Engram project marker and **is** tracked. Engram's actual database lives globally at `~/.engram/engram.db` (outside this repo, never committed). Deleting the local marker would make Engram fall back to deriving the project name from the directory; keep the marker so project detection stays explicit.

## Editing the guides

- Bump the "Last updated" date at the top of `PLUGIN_INSTALL_GUIDE.md` when you change its inventory or process.
- When adding/removing a plugin from the system, update the matching format table in the "Current inventory" section AND the install-process example if the method is non-standard (e.g. sforzando's Aria engine dependency, Kontakt 8's MSI-patched install, yabridge bridging).
- Verify claims against the machine before writing them — these guides are meant to reflect verified reality, not speculation. If a command or path in the guide no longer matches the system, fix the guide, not the other way around.
