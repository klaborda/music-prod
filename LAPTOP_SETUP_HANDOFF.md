# Laptop setup handoff — Fedora 45 REAPER machine

Written 2026-12-03. Resume point for the laptop setup walkthrough. Once everything here is done, fold this into `PLUGIN_INSTALL_GUIDE.md` (Laptop inventory tables) and delete this file.

## Done (verified on the machine)

**REAPER 7.86** at `~/opt/reaper/REAPER/`, launched via `~/.local/bin/reaper` (a wrapper script that sets `LD_LIBRARY_PATH=~/.local/lib`; real binary saved as `~/.local/bin/reaper.real`).

**REAPER extensions — `~/.config/REAPER/UserPlugins/`:**

| Extension | Version | How |
|---|---|---|
| ReaPack | 1.2.6 | Prebuilt binary from GitHub `cfillion/reapack` — **no source build needed on Fedora** (libxml2.so.2 present). ldd clean. |
| SWS | 2.14.0.7 | Prebuilt `sws-2.14.0.7-Linux-x86_64-9daba634.tar.xz` from sws-extension.org pre-release dir, extracted over `~/.config/REAPER/`. ldd clean. |
| ReaFruit MIDI Editor | 1.2.x | Installed via ReaPack from repo `https://reafruit.app/reapack/index.xml` (ships its own `reafruit_imgui-x86_64.so`, no separate ReaImGui needed). **If not yet done:** make it the default MIDI editor via Preferences → Mouse Modifiers → Media item → double click → replace default with "ReaFruit MIDI Editor: Open editor or media item properties (mouse modifier)". |

**Native plugins (all ldd-verified, archives kept in `~/MusicProduction/<Name>/`):**

| Plugin | Version | Formats | Install note |
|---|---|---|---|
| LSP Plugins | 1.2.37 | VST3 | `dnf install lsp-plugins-vst3`, bundle symlinked: `~/.vst3/lsp-plugins.vst3 → /usr/lib64/vst3/` (note: lib64 on Fedora) |
| BYOD | 1.3.0 | VST3/LV2/CLAP/standalone | from GitHub release .deb, extracted user-local |
| GATE-12 | 1.3.3 | VST3/LV2 | github.com/tiagolr/gate12 |
| PaulXStretch | 1.6.0 | VST3/CLAP/standalone | **built from source** at `~/MusicProduction/paulxstretch/paulxstretch-1.6.0/` (ninja, Release, C++17); JUCE X11 fix patch applied to `deps/juce` (the BREAKING-CHANGES.txt hunk was skipped — doesn't apply, doesn't matter); standalone → `~/.local/bin/paulxstretch` |
| niner | 1.0.1 | VST3/CLAP/standalone | github.com/hyperfocusdsp/niner — note: it's a **kick drum synth**, not a reverb |
| Nekobi | 1.7 | VST3/LV2/CLAP/VST2 | DISTRHO/DPF-Plugins v1.7 |
| Dexed | 1.1.1 | VST3/CLAP/standalone | **no LV2 build upstream** |
| Geonkick | 3.9.1 | VST3/LV2/standalone | presets in `~/.local/share/geonkick/presets/` |
| Sitala | 1.0.9 | VST2/standalone/kits | extracted from .deb; kits in `~/.local/share/sitala/kits/`. Needs `libcurl-gnutls.so.4` — shim at `~/.local/lib/libcurl-gnutls.so.4 → /usr/lib64/libcurl.so.4`, loaded via the reaper wrapper script above |
| Surge XT + Effects | 1.3.4 | VST3/LV2/CLAP/standalone | github.com/surge-synthesizer/releases-xt; factory data in `~/.local/share/Surge XT/` |
| Vital | 1.6.4 | VST3/CLAP/VST2/standalone | **installed as RPM system-wide** (`dnf install ~/MusicProduction/VitalInstaller.rpm`), bundles symlinked from `/usr/lib/{vst3,clap,vst}/` |
| sfizz | 1.2.3 | VST3/LV2/standalone | GitHub stopped shipping Linux plugin prebuilts after 0.5.1 — got it from COPR **ycollet/audinux** (fedora-42 RPMs, extracted with rpm2cpio). No CLAP upstream. |
| sforzando | 1.982 | VST3/CLAP (symlinks) + standalone | Upstream ships .debs now (not AppImage). Extracted to `~/MusicProduction/sforzando/app/`; Aria engine wired user-local via `~/.config/Plogue/{Aria,sforzando}/.config`; `sudo ln -sfn ~/MusicProduction/sforzando/app/opt/Plogue /opt/Plogue` done (kills the harmless base_dir warning); gtkmm dep is **`gtkmm3.0`** (with a dot) on Fedora 45 — `gtkmm30` does not exist |

**Wine / yabridge:**
- Wine 11.22 (Staging) installed via dnf.
- yabridge 5.1.1 extracted to `~/.local/share/yabridge/` (auto-detected by yabridgectl; VST2 → `~/.vst/yabridge/`, VST3 → `~/.vst3/yabridge/`).
- `yabridgectl sync` **not run yet** — nothing in the Wine prefix to bridge yet.

## Pending (in order)

1. ~~Valhalla Room + VintageVerb~~ — **DONE 2026-12-04** (silent Inno install, dev-yabridge bridges, adjacent-keyfile silent auth). VintageVerb: staged identically to Room — confirm it shows licensed on first open. Memlock fix applies at next login.
2. ~~SFZ libraries~~ — **DONE 2026-12-04.** All 4 copied to `~/MusicProduction/sfz-libraries/` from the optimus mount. The mount's TR-909 folder had raw samples only; `TR-909 Detroit.sfz` (GM keys 35–51) was recreated by hand.
3. ~~Serum 2~~ — **DONE 2026-12-04.** Beta 26-10-01 from the optimus mount: plugin → `~/.vst3/Serum2.vst3` (ldd clean), presets 2.1.4 → `~/Documents/Xfer/Serum 2 Presets/`. X11-only: use the Xephyr REAPER if the GUI misbehaves under niri.
4. **Vital factory content.** `~/MusicProduction/FactoryContent.vitalbank` is in place; load it once via Vital's UI (drag or preset browser import). Bonus: `Free-Vital-Presets-AngelicVibes.zip` also exists on the optimus mount (Installers/Linux/) if wanted.
5. ~~Second pass on Windows plugins~~ — **DONE 2026-12-04** (except NI). Installed + bridged, 64-bit only: STFU, SPAN (Inno, not NSIS as the desktop guide said), Kick 2, ISOL8, Iota Mini (raw file copy — presets at `~/MusicProduction/Iota-Mini-PC/Iota-Mini-PC/Iota Mini Presets/`, do not move), Cthulhu + LFO Tool (Xfer NSIS ignores `/S` — clicked through inside Xephyr; landed in the `(x86)` VST3 tree, which had to be registered with yabridgectl). 32-bit DLLs blacklisted (no bitbridge in this yabridge build). Still open if ever wanted: **FM8/FM8 FX and Kontakt 8** — NI installers only exist on the desktop; Kontakt additionally needs the MSI-patched install + activation per `PLUGIN_ACTIVATION_GUIDE.md`. Iota Mini's first-load "choose presets folder" prompt still needs a pass inside the Xephyr REAPER.
6. **First full REAPER session check (normal session):** let it scan `~/.vst;~/.vst3`, confirm the FX browser lists everything (Serum 2, the SFZ libs, and the 10 new bridges are new since the last scan). Remember: bridged plugins' *audio* works in the normal session — only their GUI windows are blank; use Xephyr when a GUI is needed.
7. ~~Fold this handoff into `PLUGIN_INSTALL_GUIDE.md`~~ — done 2026-12-04 (updated again same day for SFZ + Serum + Windows pass). Delete this file once the remaining one-time GUI bits are done (Vital bank load, Iota presets prompt, optional NI plugins).
