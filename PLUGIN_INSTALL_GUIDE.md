# REAPER Plugin Install Guide

Reference for installing audio plugins, with the current inventory of installed plugins per machine. Last updated 2026-12-03.

## Systems covered

| | **Desktop** | **Laptop** |
|---|---|---|
| Distro | Garuda Linux (Arch) | Fedora 45 |
| Package manager | `pacman` | `dnf` (dnf5) |
| REAPER | installed (see inventory below) | REAPER 7.86 at `~/opt/reaper/REAPER/`, `reaper` symlinked into `~/.local/bin/` |
| REAPER config | `~/.config/REAPER/` | `~/.config/REAPER/` — same `vstpath=~/.vst;~/.vst3` scan path; no extensions/scripts installed yet |
| Display session | KDE Plasma on Wayland (X11 session available) | Wayland only (`/usr/share/xsessions/` is empty — no X11 session option installed) |
| Wine / yabridge | `wine-staging 11.19` + `yabridge 5.1.1` | not installed (`wine 11.22` is available via `sudo dnf install wine`; yabridge is **not** in Fedora repos) |

Distro-specific steps are marked **Garuda/Arch** or **Fedora** where they differ; everything else applies to both machines.

---

## Plugin formats on Linux

| Format | Bundle layout | REAPER support | User install path |
|---|---|---|---|
| **VST3** | `Name.vst3/Contents/x86_64-linux/Name.so` | Native | `~/.vst3/` |
| **LV2** | `Name.lv2/` (contains `.so`, `.ttl`) | Native | `~/.lv2/` |
| **CLAP** | `Name.clap` (single file or bundle) | Native | `~/.clap/` |
| **VST2 (native Linux)** | `Name.so` (single ELF file) | Native | `~/.vst/` |
| **VST2 (Windows)** | `Name.dll` → yabridge `Name.so` shim | Via yabridge | `~/.vst/yabridge/` |
| **REAPER extension** | `reaper_*.so` binary | Loaded at startup | `~/.config/REAPER/UserPlugins/` |
| **ReaScript** | `.lua` / `.eel` scripts | Run from Action list | `~/.config/REAPER/Scripts/` |

> This system's REAPER FX scan path: `~/.vst;~/.vst3` (set in `reaper.ini`, `vstpath=`). Both native Linux VST2 `.so` files and yabridge shims under `~/.vst/yabridge/` are picked up here.
> System-wide plugins live in `/usr/lib/{vst3,lv2,clap}/` and are linked into the user folders via symlinks (see below).

---

## General install process

### 1. Download
Download the Linux build. Most plugins ship as a `.zip` / `.tar.gz` archive containing a `linux/` folder with `VST3/`, `LV2/`, and sometimes `CLAP/` subfolders (e.g. GATE-12, BYOD).

### 2. Verify dependencies (recommended)
Before installing a binary plugin, check that all its libraries resolve:
```bash
ldd /path/to/extracted/Name.so | grep "not found"
```
If anything is missing, install the dependency (**Garuda/Arch:** `sudo pacman -S <pkg>`; **Fedora:** `sudo dnf install <pkg>`). A missing entry means the plugin will silently fail to load in REAPER.

> ⚠️ **Garuda/Arch libxml2 gotcha:** Rolling-release Arch ships libxml2 2.15+ (soname `libxml2.so.16`), but some prebuilt REAPER extensions (e.g. ReaPack) link the old `libxml2.so.2`. Those must be built from source against the system libxml2. ReaImGui's prebuilt binary links the new soname and works as-is.
>
> **Fedora 45:** both sonames are present (`libxml2.so.2` and `libxml2.so.16`), so prebuilt extensions that link either one are expected to resolve — verify with `ldd | grep "not found"` before building anything from source.

### 3. Install to the user folder
Copy the bundle (the whole `.vst3` / `.lv2` directory, or the `.clap` file) into the matching user folder:
```bash
# VST3 (copy the whole bundle directory)
cp -r extracted/linux/VST3/Name.vst3 ~/.vst3/

# LV2 (copy the whole bundle directory)
cp -r extracted/linux/LV2/Name.lv2 ~/.lv2/

# CLAP (copy the file or bundle)
cp -r extracted/linux/CLAP/Name.clap ~/.clap/

# Native Linux VST2 (single .so file)
cp extracted/linux/Name.so ~/.vst/Name.so

# Set executable bit on the binary inside
chmod +x ~/.vst3/Name.vst3/Contents/x86_64-linux/*.so
chmod +x ~/.lv2/Name.lv2/*.so
chmod +x ~/.vst/Name.so
```

### 4. Make REAPER find it
- **VST3 / VST2:** REAPER auto-scans `~/.vst3` and `~/.vst` on launch. If REAPER is running, trigger a rescan: `Options → Preferences → Plug-ins → VST → Clear cache/re-scan`, or simply restart REAPER.
- **LV2 / CLAP:** Scanned automatically on launch; restart REAPER after adding one.
- After scanning, the plugin appears in the **FX browser** — search by name and add it to a track's FX chain.

### 5. (Optional) System-installed plugins via symlinks
Plugins installed through the package manager (e.g. `surge-xt`, `geonkick`, `sfizz`, `tx16wx` on Garuda) land in `/usr/lib/{vst3,lv2,clap}/`. To make REAPER's user scan path find them without editing the scan path, symlink the bundle into the user folder:
```bash
ln -s /usr/lib/vst3/Surge\ XT.vst3        ~/.vst3/Surge\ XT.vst3
ln -s /usr/lib/lv2/Surge\ XT.lv2          ~/.lv2/Surge\ XT.lv2
ln -s /usr/lib/clap/Surge\ XT.clap        ~/.clap/Surge\ XT.clap
```
A symlink is enough — the host follows it into the real bundle. This keeps the package manager as the source of truth while exposing plugins to REAPER.

> **Fedora 45 package availability (verified):** `lsp-plugins-vst3` is packaged (`dnf install lsp-plugins-vst3`). Fedora uses `/usr/lib64/` instead of Arch's `/usr/lib/` for system libs — check the actual path after install and adjust symlink targets accordingly. `yabridge`, `surge-xt`, `geonkick`, `sfizz`, `tx16wx` are **not** in the default repos — install from upstream releases or a COPR.

---

## Special cases

### REAPER extensions (ReaPack, ReaImGui, SWS, …)
These are `.so` binaries that REAPER loads at startup (they appear under the **Extensions** menu), not FX plugins. Install into `~/.config/REAPER/UserPlugins/` and **restart REAPER** (not just a rescan).

- **ReaPack** on the Desktop was built from source (`~/reapack-src/`) because Arch's libxml2 broke the prebuilt binary (old libxml2 soname). Build flags that worked: `cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_STANDARD=17` (the C++17 pin is required for GCC 16). The CMake install step auto-targets `~/.config/REAPER/UserPlugins/`. **Laptop:** Fedora 45 still ships `libxml2.so.2`, so the prebuilt binary is expected to work there — try it before building from source.
- **ReaImGui** prebuilt binary works as-is, but a manual binary-only install is incomplete — the `imgui.lua` API shim must also be placed where `reaper.ImGui_GetBuiltinPath()` points (`~/.config/REAPER/Scripts/ReaTeam Extensions/API/imgui.lua`), or Lua scripts that `require('imgui')` will fail. Installing ReaImGui through ReaPack handles this automatically.

### ReaScripts / ReaPack packages
Scripts (`.lua`, `.eel`) are installed via **ReaPack**: `Extensions → ReaPack → Import repositories…` (paste the **raw `index.xml` URL**, not the repo page URL) → `Extensions → ReaPack → Browse packages` → Install. They land in `~/.config/REAPER/Scripts/` and are run from the **Action list** (assign a shortcut to run them).

### Windows VSTs via yabridge
yabridge (**Desktop: `yabridge 5.1.1` + `yabridgectl`; Laptop: not installed yet**) bridges Windows VST2/VST3 plugins to Linux hosts. Windows `.dll`s are stored under the Wine prefix (`~/.wine/drive_c/Program Files/Vstplugins/`), and yabridge generates matching `.so` shim files in `~/.vst/yabridge/`. After adding a new Windows plugin:
```bash
yabridgectl sync   # scan Wine prefix and (re)generate .so shims
```
REAPER then sees the bridged `.so` in `~/.vst/yabridge/` and loads the Windows plugin through Wine.

> **Fedora install path (verified state, not yet done on the laptop):** yabridge is not in Fedora repos. Install Wine first (`sudo dnf install wine` — `wine 11.22` available), then use yabridge's prebuilt tarball from GitHub Releases: extract to `~/.local/share/yabridge/` and point `yabridgectl` at it (`yabridgectl add ~/.local/share/yabridge`). yabridgectl ships inside the same tarball.

#### ⚠️ Known issue: bridged plugin GUIs unresponsive under Wayland + Wine 10/11
On this system REAPER runs under **KDE Plasma on Wayland** (`XDG_SESSION_TYPE=wayland`, `WAYLAND_DISPLAY=wayland-0`, XWayland available as `DISPLAY=:0`). Wine is `wine-staging 11.19` (Wine 9.22+ introduced a change in editor-window embedding). Symptom: a bridged VST's GUI opens and the plugin's audio works, but the **entire editor window ignores all mouse/keyboard input**. Confirmed affected plugins on this machine: **Kick 2** (VST3 + VST2) and **STFU** (VST3). The plugin itself is fine — this is an embedding/input regression, not a bad install.

Root cause: yabridge 5.1.1 (latest stable as of Oct 2026) does **not** yet contain the fix. XEMBED of the Wine editor window into REAPER's XWayland window loses pointer events under KWin + XWayland. The fix lives only on the yabridge dev branch `new-wine10-embedding` (PR #405, tracking issues #409/#393).

**Workarounds (no install):**
- `Alt+Shift+F12` to toggle KWin compositing off, then click in the plugin window (sometimes restores pointer events).
- Move/resize the editor window first (cursor-offset variant of the bug).

**Real fixes:**
1. **Run REAPER under an X11 session** (**Garuda**). Install `plasma-workspace-x11` (pulls `kwin_x11`; not currently installed), then at the SDDM login screen pick **"Plasma (X11)"** before logging in. Confirm with `echo $XDG_SESSION_TYPE` → `x11`. Under plain X11, yabridge's XEMBED works correctly and all bridged plugin GUIs become interactive. Most robust fix — resolves every bridged plugin at once.
   **Fedora:** there is no X11 session to switch to — the laptop's `/usr/share/xsessions/` is empty (Wayland-only). The X11-session fix is unavailable; use fix 2, or run REAPER through a nested X server (`weston --xwayland` / Xephyr) if the dev build doesn't pan out. (Untested on this machine — update when the laptop gets its first bridged plugin.)
2. **Install yabridge `new-wine10-embedding` dev build** (GitHub Actions automated builds for PR #405). Override `yabridge.path` in `~/.config/yabridgectl/config.toml` to point at the new `yabridge` binary, then `yabridgectl sync`. Keeps the Wayland session but runs a dev yabridge.

> Note: STFU ships VST3-only, so the "try the VST2 build instead" workaround that sometimes helps for Kick 2 is **not** available for STFU.
> Note: Serum 2 (native Linux VST3, not bridged) is also X11-only — under a Wayland session launch REAPER via XWayland (`GDK_BACKEND=x11`) or use a full X11 session. Running an X11 session fixes both Serum 2 and the yabridge regression simultaneously.

### Portable AppImage plugins
Apps like sforzando ship as AppImages with their plugins inside the squashfs. Extract/symlink the inner bundle into the user folder:
```bash
ln -s /home/klaborda/MusicProduction/sforzando/app/usr/lib/vst3/sforzando.vst3 ~/.vst3/sforzando.vst3
ln -s /home/klaborda/MusicProduction/sforzando/app/usr/lib/clap/sforzando.clap  ~/.clap/sforzando.clap
```

#### sforzando: the Aria engine dependency (IMPORTANT)
The sforzando VST3/CLAP `.so` files are **thin stubs** (~816KB) that `dlopen` the real Aria engine (`libAria.so`, ~5.9MB) at runtime. Without the engine reachable, REAPER shows the CLAPi as "can't be loaded" and the VST3 silently fails — the stub log says `Plogue Engine configuration engine path is empty!`. The engine lives in the AppImage extract at `~/MusicProduction/sforzando/app/opt/Plogue/Aria/libAria.so`. Two ways to make it reachable (either works):

1. **User-local (no sudo) — engine path via HOME config.** Create `~/.config/Plogue/Aria/.config` with `"path": "/home/klaborda/MusicProduction/sforzando/app/opt/Plogue/Aria/libAria.so"` (and `base_dir`), plus `~/.config/Plogue/sforzando/.config` with the product `base_dir`. The stub reads these on load. This makes the engine initialize but leaves a non-fatal `Can't get base_dir from registry` warning for the default bank (the products registry hardcodes `/opt/Plogue/`). SFZ files still load and play fine.

2. **Vendor-intended layout (one sudo, cleanest).** Symlink the whole Plogue folder to where the registry expects it:
   ```bash
   sudo ln -sfn /home/klaborda/MusicProduction/sforzando/app/opt/Plogue /opt/Plogue
   ```
   This resolves both the engine path AND the products registry, so the default bank + full GUI load cleanly. `/opt` is the standard Linux location for vendor app engines — the Aria engine is a shared app resource, not a VST plugin, so it does not belong in `~/.vst3`.

> The standalone launcher is `~/MusicProduction/sforzando/sforzando.sh` (cd's into `app/opt/Plogue/sforzando` and execs `./sforzando`; requires `gtkmm3`). After fixing the engine path, restart REAPER (or re-scan VST3/CLAP) so it retries loading the stubs.

### SFZ / sample libraries (loaded by sforzando, sfizz, or TX16Wx)
SFZ libraries are **not** plugins — they're sample libraries (`.sfz` files + `.flac`/`.wav` samples) played by an SFZ player plugin. Store them outside the plugin scan paths to avoid clutter, e.g. `~/MusicProduction/sfz-libraries/`. To use one, add sforzando (or sfizz) as an FX on a track and open the `.sfz` file, or **register a `.bank.xml`** by dragging it onto the sforzando UI (gives a proper GUI + loading menu).
```bash
# Example: extracting a downloaded SFZ library
unzip -q Big_Rusty_Drums_1100.zip -d ~/MusicProduction/sfz-libraries/Big_Rusty_Drums
```
Karoryfer's SFZ libraries (Big Rusty Drums, Drummer's Paradise, etc.) are the gold standard for free SFZ drums — see https://github.com/sfzinstruments or https://shop.karoryfer.com/pages/free-samples.

### Drum samplers / percussion synths (no samples bundled with the install)
Some drum instruments need samples dropped onto their pads (Sitala) or are pure synthesizers (Geonkick). These install like a normal plugin, but kit content lives in a separate data folder:
- **Sitala** (native Linux VST2): factory kits ship in `/usr/share/sitala/kits/` (or `~/.local/share/sitala/kits/` for a user install). The `Clean 808.sitala` factory kit provides an instant 808 kit. Drag any 909/808 one-shots onto its 16 pads for custom kits.
- **Geonkick** (percussion *synthesizer*): presets are `.geonkick` synth-parameter files, each typically a **single** percussive sound — not a full kit. Use the kit presets (`AVL-Drumkit`, `TimeKit`, `DigitalSamba` under `/usr/share/geonkick/presets/`) for a full kit, or stack one Geonkick instance per drum voice on separate tracks. To synthesize a 909-style kick from scratch: New → sine oscillator + pitch envelope + amp envelope + optional distortion.

### Serum 2 (Linux Beta — no installer)
Xfer ships Serum 2 Linux as a bare `.vst3` bundle inside a `.tar.xz`, with **no installer** and a **separate** factory-presets archive. Requirements: AVX2 CPU, GLIBC ≥2.38, a DAW supporting VST3 `IPluginFactory3::setHostContext` + X11, and `kdialog`/`zenity` for file dialogs.
```bash
# 1. Plugin bundle -> ~/.vst3 (native VST3, NOT yabridge)
tar -xJf Serum2_Linux_Beta_*.tar.xz -C ~/.vst3

# 2. Factory presets -> ~/Documents/Xfer/Serum 2 Presets
mkdir -p ~/Documents/Xfer
tar -xzf Serum_2_Presets_*.tar.gz -C ~/Documents/Xfer
```
The bundle exposes two classes: `Serum 2` (instrument) and `Serum 2 FX`. On first launch Serum looks for `~/Documents/Xfer/Serum 2 Presets`; if missing it prompts you to locate the folder (any writable path works). Verify deps with `ldd ~/.vst3/Serum2.vst3/Contents/x86_64-linux/Serum2.so | grep "not found"`. **Wayland note:** Serum is X11-only; on a Wayland session run REAPER under XWayland (GDK_BACKEND=x11 or a full X11 session). Beta support is via Discord `#linux-testing`, not Xfer support.

---

## Current inventory — Desktop (Garuda Linux)

### VST3 — `~/.vst3/` (15 entries)
| Plugin | Install method | Target |
|---|---|---|
| BYOD | Bundle (copy) | `~/.vst3/BYOD.vst3` |
| LSP Plugins | Symlink → system | `/usr/lib/vst3/lsp-plugins.vst3` — single bundle containing all LSP plugins (EQs, compressors, limiters, analyzers, etc.); installed via `pacman -S lsp-plugins-vst3` (Arch `extra`, v1.2.35). LV2/CLAP sub-packages not installed. |
| Dexed | Bundle (copy) | `~/.vst3/Dexed.vst3` |
| GATE-12 | Bundle (copy) | `~/.vst3/GATE-12.vst3` |
| Geonkick | Symlink → system | `/usr/lib/vst3/Geonkick.vst3` — percussion *synth* (not sample player); kit presets `AVL-Drumkit`/`TimeKit` in `/usr/share/geonkick/presets/`, 34-out VSTi |
| Nekobi | Bundle (copy) | `~/.vst3/Nekobi.vst3` |
| PaulXStretch | Bundle (copy) | `~/.vst3/PaulXStretch.vst3` — extreme time-stretching/spectral FX (v1.6.0, native Linux, GPL-3.0). No prebuilt Linux binary ships on GitHub releases (only Mac/Win); built from the AUR `paulxstretch` PKGBUILD via `makepkg -f` and copied into user dirs (the final `pacman -U` system install needs sudo, so it was installed as a user-local copy instead). All three formats installed: VST3, CLAP, standalone (`~/.local/bin/paulxstretch`). |
| niner | Bundle (copy) | `~/.vst3/niner.vst3` |
| Serum 2 | Bundle (copy) | `~/.vst3/Serum2.vst3` — Xfer wavetable synth (Linux Beta, plugin v2.1.5, VST SDK 3.7.12). No installer: `tar -xJf Serum2_Linux_Beta_*.tar.xz -C ~/.vst3`. Bundle ships both `Serum 2` (instrument) and `Serum 2 FX` classes. Requires AVX2 CPU, GLIBC ≥2.38, and **X11** — under a Wayland session launch REAPER via XWayland. Factory presets in `~/Documents/Xfer/Serum 2 Presets/` (extract of `Serum_2_Presets_2.1.4.tar.gz`, 1.4 GB). Download archives kept in `~/MusicProduction/`. |
| sfizz | Symlink → system | `/usr/lib/vst3/sfizz.vst3` |
| sforzando | Symlink → AppImage | `~/MusicProduction/sforzando/app/usr/lib/vst3/sforzando.vst3` — thin stub; needs Aria engine reachable (see "sforzando: the Aria engine dependency" above) |
| Surge XT | Symlink → system | `/usr/lib/vst3/Surge XT.vst3` |
| Surge XT Effects | Symlink → system | `/usr/lib/vst3/Surge XT Effects.vst3` |
| TX16Wx | Symlink → system | `/usr/lib/vst3/TX16Wx.vst3` |
| Vital | Bundle (copy) | `~/.vst3/Vital.vst3` — spectral wavetable synth; extracted from `~/MusicProduction/VitalInstaller/` (official Linux build). Factory presets in `~/MusicProduction/FactoryContent.vitalbank` (load via Vital's UI). Standalone at `~/.local/bin/vital`. |

### LV2 — `~/.lv2/` (4 entries)
| Plugin | Install method | Target |
|---|---|---|
| BYOD | Bundle (copy) | `~/.lv2/BYOD.lv2` |
| GATE-12 | Bundle (copy) | `~/.lv2/GATE-12.lv2` |
| Surge XT | Symlink → system | `/usr/lib/lv2/Surge XT.lv2` |
| Surge XT Effects | Symlink → system | `/usr/lib/lv2/Surge XT Effects.lv2` |

### CLAP — `~/.clap/` (7 entries)
| Plugin | Install method | Target |
|---|---|---|
| BYOD | File (copy) | `~/.clap/BYOD.clap` |
| niner | File (copy) | `~/.clap/niner.clap` |
| PaulXStretch | File (copy) | `~/.clap/PaulXStretch.clap` — see VST3 row; built from AUR PKGBUILD, copied user-local. |
| sforzando | Symlink → AppImage | `~/MusicProduction/sforzando/app/usr/lib/clap/sforzando.clap` — same Aria engine dependency as the VST3 |
| Surge XT | Symlink → system | `/usr/lib/clap/Surge XT.clap` |
| Surge XT Effects | Symlink → system | `/usr/lib/clap/Surge XT Effects.clap` |
| Vital | File (copy) | `~/.clap/Vital.clap` — spectral wavetable synth; see VST3 row for install source. |

### VST2 (native Linux) — `~/.vst/` (2 entries)
Native Linux VST2 plugins (ELF `.so` files, not yabridge shims). REAPER scans `~/.vst/` directly.
| Plugin | Install method | Target | Notes |
|---|---|---|---|
| Sitala 1.0.9 | Extracted from `.deb` (copy) | `~/.vst/Sitala.so` | Last native Linux build (2.x is paid, Win/Mac only — runs via yabridge per reports). Standalone at `~/.local/bin/sitala`, factory kits at `~/.local/share/sitala/kits/` (incl. `Clean 808.sitala`). Harmless `libcurl-gnutls.so.4` version warning at launch. |
| Vital | Bundle (copy) | `~/.vst/Vital.so` | Spectral wavetable synth; extracted from `~/MusicProduction/VitalInstaller/` (official Linux build). All formats installed (VST3/CLAP/VST2); standalone at `~/.local/bin/vital`. |

### VST3 (Windows, via yabridge) — Wine prefix `~/.wine/drive_c/Program Files/Common Files/VST3/`
yabridgectl manages these; Windows `.vst3` files live in the Wine prefix, yabridge generates matching `.so` shims in `~/.vst3/yabridge/`. REAPER scans `~/.vst3` and picks up the shims. Re-run `yabridgectl sync` after adding one.
| Plugin | Windows VST3 location | Notes |
|---|---|---|
| Iota Mini | `~/.wine/drive_c/Program Files/Common Files/VST3/Iota Mini.vst3` | Free synth (Angelic Vibes). Extracted from `~/MusicProduction/Iota-Mini-PC.zip`. Also installed as VST2 (see below). Factory presets (`.mse`) at `~/MusicProduction/Iota-Mini-PC/Iota Mini Presets/` — on first load the plugin prompts "choose folder"; point it there. Do not move that folder. |
| ISOL8 | `~/.wine/drive_c/Program Files/Common Files/VST3/TBProAudio/ISOL8.vst3` | TBProAudio free mix-monitoring tool (v2.9.4, 5-band solo/mute splitter). Windows-only (no native Linux build). Installed silently via Wine: `wine ISOL8_Installer.exe /VERYSILENT /SP- /NORESTART /SUPPRESSMSGBOXES /NOCANCEL` (Inno Setup installer inside `ISOL8_Installer_WIN_294.zip`; GPU build, OpenGL GUI). Installer also drops a VST2 at `C:\Program Files\Steinberg\VSTPlugins\TBProAudio\ISOL8.dll` and AAX — both outside yabridge's scan paths, so only the VST3 is bridged. Uninstaller at `C:\Program Files\TBProAudio\ISOL8\unins000.exe`. Installer archive kept in `~/MusicProduction/`. |
| Kick 2 x64 | `~/.wine/drive_c/Program Files/Common Files/VST3/Kick 2 x64.vst3` | Also installed as VST2 (see below). |
| Kontakt 8 | `~/.wine/drive_c/Program Files/Common Files/VST3/Kontakt 8.vst3` | NI sampler; activation documented in `PLUGIN_ACTIVATION_GUIDE.md`. |
| SPAN | `~/.wine/drive_c/Program Files/Common Files/VST3/SPAN.vst3` | Voxengo free FFT spectrum analyzer (v3.24). No native Linux build — Windows VST3 only. Installed silently via Wine: `wine VoxengoSPAN_324_Win32_64_VST_VST3_AAX_setup.exe /S` (NSIS installer; no VST2 shipped, only VST3 + AAX). Docs at `C:\Program Files\Voxengo\Voxengo SPAN\`. Installer kept in `~/MusicProduction/`. |
| STFU | `~/.wine/drive_c/Program Files/Common Files/VST3/STFU.vst3` | ZEEK free volume shaper / sidechainer (v1.0.4). VST3-only, Windows x64 — **no native Linux build**, runs via yabridge. Single-file VST3 (not a bundle). Installed silently via Wine: `wine STFU-v1.0.4-setup-win-x64.exe /S` (NSIS installer; download `https://zeeks.app/releases/v1.0.4/STFU-v1.0.4-setup-win-x64.exe`). Uninstaller at `C:\ProgramData\ZEEK\STFU\uninstall\`. Installer kept in `~/MusicProduction/`. |
| ValhallaRoom | `~/.wine/drive_c/Program Files/Common Files/VST3/ValhallaRoom.vst3` | Reverb; licensed via `*.vkeyfile` (see activation guide). |
| ValhallaVintageVerb | `~/.wine/drive_c/Program Files/Common Files/VST3/ValhallaVintageVerb.vst3` | Reverb; licensed via `*.vkeyfile` (see activation guide). |

### VST2 (Windows, via yabridge) — `~/.vst/yabridge/` (5 plugins)
yabridgectl manages these; `.dll`s live in the Wine prefix, `.so` shims live here.
| Plugin | Windows DLL location |
|---|---|
| Cthulhu | `~/.wine/drive_c/Program Files/Vstplugins/Cthulhu_x64.dll` |
| FM8 | `~/.wine/drive_c/Program Files/Native Instruments/VSTPlugins 64 bit/FM8.dll` |
| FM8 FX | `~/.wine/drive_c/Program Files/Native Instruments/VSTPlugins 64 bit/FM8 FX.dll` |
| Iota Mini | `~/.wine/drive_c/Program Files/Vstplugins/Iota Mini.dll` — free synth (Angelic Vibes); also installed as VST3 (see above). Presets at `~/MusicProduction/Iota-Mini-PC/Iota Mini Presets/`. |
| Kick 2 | `~/.wine/drive_c/Program Files/Vstplugins/Kick 2 x64.dll` |

### REAPER extensions — `~/.config/REAPER/UserPlugins/` (3)
| Extension | Source | Notes |
|---|---|---|
| ReaPack v1.2.6 | Built from source (Codeberg) | Required because prebuilt links old libxml2 soname. Provides `Extensions → ReaPack`. |
| ReaImGui 0.10.0.5 | Prebuilt binary (Codeberg) + `imgui.lua` shim | Binary at `UserPlugins/`, shim at `Scripts/ReaTeam Extensions/API/imgui.lua`. Required by Fluent MIDI Editor. |
| SWS 2.14.0.7 | Prebuilt binary (`sws-2.14.0.7-Linux-x86_64.tar.xz`) | Extracted over `~/.config/REAPER/`: `reaper_sws-x86_64.so` → `UserPlugins/`, `sws_python*.py` → `Scripts/`, 82 groove files → `Data/Grooves/`. No missing `ldd` deps. Restart REAPER to load. |

### ReaScripts — `~/.config/REAPER/Scripts/` (3 sources)
| Source | Contents |
|---|---|
| Cockos | Default theme adjuster images (bundled with REAPER) |
| Fluent MIDI Editor | Multi-track piano-roll editor (ReaPack package, 17 Lua files). Run "Fluent MIDI Editor - Open" from the Action list. |
| ReaTeam Extensions | `API/imgui.lua` — the ReaImGui Lua loader shim. |

### SFZ / sample libraries — `~/MusicProduction/sfz-libraries/` (4 libraries)
Sample libraries played by an SFZ player plugin (sforzando / sfizz / TX16Wx). Not scanned as plugins — load the `.sfz` directly, or register the `.bank.xml` with sforzando for the full GUI.
| Library | Size | Source | Notes |
|---|---|---|---|
| Big Rusty Drums | 707M | https://github.com/sfzinstruments/karoryfer.big-rusty-drums (v1.100, free/CC) | 4466 FLAC samples, 1980s Polish kit. Programs in `Programs/` (01-full, 02-basic, 03-kick, 04-snare, 05-toms, 06-hihat, 07-cymbals, 08-noises; plus `default/`, `ekit/` variants). Rich CC control (CC4 hi-hat, CC25-28 sticking, CC30+ toms). Drag `Big Rusty Drums.bank.xml` onto sforzando to register. Requires sforzando 1.933+. |
| SalamanderGrandPiano | 1.4G | https://github.com/sfzinstruments/salamander-grand-piano | Grand piano. |
| SplendidGrandPiano | 145M | https://github.com/sfzinstruments/splendid-grand-piano | Smaller grand piano. |
| TR-909 Detroit | 5.8M | https://oramics.github.io/sampled/DM/TR-909/Detroit/ (free) | 14× 24-bit/44.1kHz stereo WAV one-shots (Roland TR-909 recorded via API + Neve). Custom `.sfz` at `TR-909 Detroit.sfz` maps all 14 to standard GM drum keys 35-51 (kick×2, snare, rim, clap×2, toms×2, hi-hats×4, crash, ride). Samples in `samples/`; load the `.sfz` in sforzando/sfizz/TX16Wx. Note: `ride.wav` and `tom-l.wav` are coincidentally identical byte size but distinct audio (different MD5s). |

---

## Current inventory — Laptop (Fedora 45)

Fresh install as of 2026-12-03. Only REAPER is on the machine so far — no plugins, no Wine, no yabridge. The tables below get filled in from verified installs during laptop setup (same rules as the desktop: write what's actually installed, not what's planned).

| Item | State |
|---|---|
| REAPER | 7.86, installed to `~/opt/reaper/REAPER/` from the official `reaper7.86_linux_x86_64.tar.xz` via `install-reaper.sh --install ~/opt/reaper --integrate-user-desktop`; `reaper` symlinked into `~/.local/bin/`; uninstall via `~/opt/reaper/REAPER/uninstall-reaper.sh` |
| REAPER config | `~/.config/REAPER/` pre-existed with desktop-synced settings (`vstpath=~/.vst;~/.vst3`, `reapack.ini`, BR.ini) but **no extensions installed** (`UserPlugins/` empty) — ReaPack/SWS/ReaImGui still need installing here |
| VST3 / LV2 / CLAP / VST2 | none installed (`~/.vst3`, `~/.lv2`, `~/.clap`, `~/.vst` don't exist yet) |
| Wine / yabridge | not installed |
| SFZ libraries | none |

---

## Quick reference: common commands

```bash
# Inspect a downloaded archive before installing
unzip -l plugin-linux.zip

# Verify a plugin's library dependencies
ldd ~/.vst3/Name.vst3/Contents/x86_64-linux/*.so | grep "not found"
ldd ~/.lv2/Name.lv2/*.so                       | grep "not found"

# Install VST3 / LV2 / CLAP / native VST2 from an extracted archive
cp -r extracted/linux/VST3/Name.vst3 ~/.vst3/
cp -r extracted/linux/LV2/Name.lv2   ~/.lv2/
cp -r extracted/linux/CLAP/Name.clap ~/.clap/
cp    extracted/linux/Name.so        ~/.vst/   # native Linux VST2
chmod +x ~/.vst3/Name.vst3/Contents/x86_64-linux/*.so ~/.lv2/Name.lv2/*.so ~/.vst/Name.so

# Extract an SFZ sample library for sforzando/sfizz to play
unzip -q Library.zip -d ~/MusicProduction/sfz-libraries/LibraryName

# Symlink a system-installed plugin into the user folder
ln -s /usr/lib/vst3/Name.vst3 ~/.vst3/Name.vst3

# Re-sync yabridge after adding a Windows plugin
yabridgectl sync

# Remove a plugin
rm -rf ~/.vst3/Name.vst3   # then re-scan in REAPER
```
