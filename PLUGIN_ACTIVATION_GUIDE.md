# Activating Native Instruments Plugins on Linux (Wine + yabridge)

A reproducible record of how **FM8**, **Kontakt 8**, and **The Grandeur** were
installed, bridged, and activated on Garuda Linux (Arch) using Wine 11.18
(Staging) and yabridge 5.1.1, starting from raw installer ISOs.

Everything here was performed in the **existing** `~/.wine` prefix (no separate
prefix, no yabridge nightly needed). A full backup of the prefix was made
before the risky steps — see [Safety net](#safety-net).

> **TL;DR of the breakthrough:** Native Access does run under plain Wine once
> you install **real PowerShell 7** + a wrapper + a `profile.ps1` that reroutes
> `Get-CimInstance Win32_Process` (this kills the "Native Access is already
> running" installer loop). Browser OAuth logins then work by launching NA a
> second time with the `native-access://...` URL as an argument (Electron
> singleton-lock delivery). Once logged in, Native Access **auto-activates**
> any owned product whose content is already on disk — no prompt needed.

---

## 0. Environment

| Component | Value |
|-----------|-------|
| OS | Garuda Linux (Arch-based) |
| Wine | wine-11.18 (Staging), `WINEPREFIX=~/.wine` (win64) |
| yabridge | yabridgectl 5.1.1 |
| Bridged plugins (pre-existing) | Cthulhu, Kick 2 (in `C:\Program Files\Vstplugins\`) |
| Tools required | `7z`, `udisksctl`, `wine`, `yabridgectl`, `git`, `uv`, `xdg-mime`, `winetricks` |

Existing yabridge config: `~/.config/yabridgectl/config.toml`
```toml
plugin_dirs = [
    '/home/klaborda/.wine/drive_c/Program Files/Common Files/VST3',
    '/home/klaborda/.wine/drive_c/Program Files/Vstplugins',
    '/home/klaborda/.wine/drive_c/Program Files/Native Instruments/VSTPlugins 64 bit',
]
vst2_location = 'centralized'
no_verify = false
blacklist = []
```
> The third `plugin_dirs` entry was **added** during this process — FM8
> installs there, and yabridge only scans paths listed in the config.

---

## 1. Safety net (do this first)

```bash
cp -a "$HOME/.wine" "$HOME/.wine.backup"
```
~9.3 GB, cheap insurance. Roll back with:
```bash
rm -rf "$HOME/.wine" && mv "$HOME/.wine.backup" "$HOME/.wine"
```
Delete the backup once everything is verified working in your DAW.

---

## 2. Inspect & install FM8 (from ISO)

### 2a. List ISO contents
These ISOs are **UDF** (Mac/PC hybrid, created by macOS DiscRec). The Linux
kernel UDF driver mounts them incompletely (it hides some files — see §3).
For a reliable listing use `7z`, not `mount`:
```bash
7z l FM8.iso
# → FM8 1.4.4 Setup PC.exe  (123 MB)   ← Windows installer
# → FM8 Installer Mac.pkg  (129 MB)   ← ignore
```

### 2b. Mount read-only and run the installer
```bash
udisksctl loop-setup -r -f FM8.iso          # → /dev/loopN
udisksctl mount -b /dev/loopN              # → /run/media/klaborda/FM8
cd "/run/media/klaborda/FM8"
wine "FM8 1.4.4 Setup PC.exe"               # GUI installer — click through
```
Result: `C:\Program Files\Native Instruments\VSTPlugins 64 bit\FM8.dll` and
`FM8 FX.dll` (64-bit VST2). Wine log noise like `richedit:ReadStyleSheet` and
`advapi:DecryptFileW ... stub` is **normal**, not errors.

### 2c. Unmount
```bash
udisksctl unmount -b /dev/loopN
udisksctl loop-delete -b /dev/loopN
```

---

## 3. Install The Grandeur (ISO needs extraction, not mount)

### 3a. Why extraction, not mount
`The_Grandeur.iso` (5 GB) contains 6 files, but the **kernel UDF mount only
exposes 2** — it hides the four large `The Grandeur Library Part 2/3/4.pkg`
files (~5 GB total). Verified by `7z l` vs `ls` on the mount. So extract
directly with 7z instead:
```bash
mkdir -p The_Grandeur_extracted
7z x The_Grandeur.iso -oThe_Grandeur_extracted -y
# all 6 files present, including the 4 large .pkg library parts
```

### 3b. Run the PC installer
The PC `Setup PC.exe` is only 3.5 MB — it installs the Kontakt Player wrapper
**and** copies the 5 GB library (which is inside those `.pkg` files on this
hybrid disc) into the prefix:
```bash
cd The_Grandeur_extracted
wine "The Grandeur 1.2.0 Setup PC.exe"     # GUI installer — click through
```
Result: library installed to
`C:\users\Public\Documents\The Grandeur Library\` (`.nki`, `.nksn`, `.nicnt`,
and `GRANDEUR_001/002/003.nkx` sample monoliths).

> ⚠️ The installer puts down the **library** but no Kontakt plugin. The
> Grandeur is a Kontakt library — it requires Kontakt (Player) to play.
> Installing Kontakt 8 is §5.

### 3c. Clean up
```bash
rm -rf The_Grandeur_extracted     # ~5 GB, redundant once installed
```

---

## 4. Bridge installed plugins with yabridge

FM8 installed into `C:\Program Files\Native Instruments\VSTPlugins 64 bit\`,
which is **not** yabridge's default scan dir. Add it to the config (the entry
shown in §0) and sync:
```bash
yabridgectl sync
# → "Finished setting up N plugins (2 new)"  (FM8.dll + FM8 FX.dll)
```
Linux bridges appear at `~/.vst/yabridge/FM8.so`, `FM8 FX.so`. Your DAW
scans `~/.vst` already (that's where Cthulhu/Kick 2 live), so FM8 is now
loadable.

---

## 5. Install Kontakt 8 (official installer is broken under Wine)

### 5a. Why a special script
The official `Kontakt 8 x.y.z Setup PC.exe` uses an **InstallAware** runtime
that corrupts its own embedded MSI database under Wine (a Wine string-pool
bug). Running it directly fails. The community fix
([HeapHeapHooray/KontaktInstallWine](https://github.com/HeapHeapHooray/KontaktInstallWine))
patches the MSI offline and installs via `msiexec`, then registers the
product with Native Access.

### 5b. Get the installer
Download `Kontakt 8 x.y.z Setup PC.exe` from your Native Instruments account
(Native Access → "My Products" / Download Manager provides a direct
installer; you do **not** need to run Native Access to download it). In our
case it arrived as `Kontakt_8_Installer.zip` containing
`Kontakt 8 8.13.1 Setup PC.exe`.

### 5c. Clone the helper and run it
```bash
git clone --depth 1 https://github.com/HeapHeapHooray/KontaktInstallWine.git
mkdir Kontakt8_extracted
7z x Kontakt_8_Installer.zip -oKontakt8_extracted -y

cd KontaktInstallWine
WINEPREFIX="$HOME/.wine" ./install.sh \
    "../Kontakt8_extracted/Kontakt 8 8.13.1 Setup PC.exe"
```
What the script does (no sudo, no compiler needed):
1. Unpacks the InstallAware installer with 7z
2. Patches the MSI's Property table offline (`msi_patch.py`, runs via `uv`)
3. `msiexec /i ... /qn ADDLOCAL=ALL ALLUSERS=1`
4. Installs the bundled `vcredist_x64.exe` (required — older msvcp140 crashes Kontakt)
5. Copies `Kontakt 8.vst3` / `.aaxplugin` to the system plugin dirs
6. Writes the product's `HKLM\Software\Native Instruments\...` registry values
   (`ni_register.py`) so Native Access sees the product

> Wine log noise — `err:richedit:ReadStyleSheet skipping optional destination`,
> `fixme:wuapi:automatic_updates_Pause`, `fixme:ver:GetCurrentPackageId ... stub`
> — is **normal**. The script's final line is `==> done. Kontakt 8 should now
> be installed at: C:\Program Files\Native Instruments\Kontakt 8`.

### 5d. Bridge Kontakt 8
```bash
yabridgectl sync     # → "1 new" (Kontakt 8.vst3)
# bridge at ~/.vst3/yabridge/Kontakt 8.vst3/
```

### 5e. Clean up the extracted installer
```bash
rm -rf Kontakt8_extracted     # ~1.2 GB, redundant once installed
```

---

## 6. Get Native Access running under Wine (the loop fix)

Native Access is required to **activate** FM8 and The Grandeur against your NI
account. It does not run under plain Wine out of the box — the installer loops
forever on "Native Access is running, please close it."

### Root cause
NA's installer checks whether NA is already running via PowerShell
(`Get-CimInstance Win32_Process | ? Path ...`). Wine's built-in
`powershell.exe` stub hangs/returns garbage, so the installer thinks NA is
running and loops. pwsh's real CIM client can't work under Wine (needs
`mi.dll`, which Wine doesn't ship).

### The fix (replicated from [selimbucher/ni-wine](https://github.com/selimbucher/native-instruments))
Install **real PowerShell 7** + a wrapper that loads a `profile.ps1`
rerouting `Get-CimInstance Win32_Process` → `Get-Process`. No compiler needed.

> **Note:** the older `jefrecantuledsma/Native-Access-Linux-Compatibility`
> repo (which described compiling a fake powershell.exe with MinGW) is
> **gone** (404). ni-wine's approach is the maintained, working one.

#### 6a. Download the three pieces
```bash
mkdir -p na-fix && cd na-fix
# PowerShell 7.4.11 (pinned by ni-wine; verify the SHA256)
curl -L -f -o PowerShell-7.4.11-win-x64.msi \
    "https://github.com/PowerShell/PowerShell/releases/download/v7.4.11/PowerShell-7.4.11-win-x64.msi"
# expected SHA256: 9579011c463a3ad6abf890736a97e2fbba9a7b4e09ce851576ccf263e15bdc97
sha256sum PowerShell-7.4.11-win-x64.msi

# Prebuilt wrapper exes (no MinGW needed)
curl -L -f -o powershell64.exe \
    "https://codeberg.org/Synchro/powershell-wrapper-for-wine/releases/download/latest/powershell64.exe"
curl -L -f -o powershell32.exe \
    "https://codeberg.org/Synchro/powershell-wrapper-for-wine/releases/download/latest/powershell32.exe"
# both should start with 'MZ' (PE header): head -c 2 powershell64.exe | xxd
```

#### 6b. Install PowerShell 7 into the prefix
```bash
WINEPREFIX="$HOME/.wine" wine msiexec /quiet /i \
    "Z:\\home\\$USER\\MusicProduction\\na-fix\\PowerShell-7.4.11-win-x64.msi" \
    ENABLE_PSREMOTING=0 REGISTER_MANIFEST=1 DISABLE_TELEMETRY=1 \
    USE_MU=0 ENABLE_MU=0 LAUNCHAPPONEXIT=0
# verify: ls "$HOME/.wine/drive_c/Program Files/PowerShell/7/pwsh.exe"
```

#### 6c. Install the wrapper exes (replace Wine's broken stubs)
```bash
P="$HOME/.wine/drive_c"
mkdir -p "$P/windows/system32/WindowsPowerShell/v1.0" \
         "$P/windows/syswow64/WindowsPowerShell/v1.0"
cp -f na-fix/powershell64.exe "$P/windows/system32/WindowsPowerShell/v1.0/powershell.exe"
cp -f na-fix/powershell32.exe "$P/windows/syswow64/WindowsPowerShell/v1.0/powershell.exe"
```

#### 6d. Write the profile.ps1 (the actual loop-fixing logic)
Write this to `~/.wine/drive_c/Program Files/PowerShell/7/profile.ps1`.
This is the verbatim `data/profile.ps1` from ni-wine — it reroutes
`Get-CimInstance`/`Get-WmiObject` `Win32_Process` to `Get-Process`, and
fixes `Start-Process` to strip the literal quotes that `@vscode/sudo-prompt`
leaves around `-FilePath` (which otherwise breaks NTK Daemon elevation):
```powershell
# ni-wine's PowerShell profile for the Wine prefix.
$env:PSModulePath = (($env:PSModulePath -split ';' | Select-Object -Skip 1 | Sort-Object -Unique) -join ';')
Remove-Module PSReadLine -Force -ErrorAction SilentlyContinue

function Register-WMIEvent {
    [Console]::Error.WriteLine('WARNING: Register-WMIEvent is not available under Wine; ignored.')
    exit 0
}

function Get-WineProcessList {
    Get-Process | ForEach-Object {
        [pscustomobject]@{
            ProcessId       = $_.Id
            Name            = $_.ProcessName + '.exe'
            Path            = $_.Path
            ExecutablePath  = $_.Path
            CommandLine     = $null
            ParentProcessId = $null
        }
    }
}

function Get-CimInstance {
    [CmdletBinding()]
    param(
        [Parameter(Position = 0)] [string]$ClassName,
        [string]$Namespace, [string]$Filter, [string[]]$Property,
        [string]$Query, [string[]]$ComputerName, [switch]$KeyOnly,
        [int]$OperationTimeoutSec
    )
    if (-not $ClassName -and $Query -match '(?i)\bfrom\s+(\w+)') { $ClassName = $Matches[1] }
    if ($ClassName -ieq 'Win32_Process') { return Get-WineProcessList }
    [Console]::Error.WriteLine("WARNING: Get-CimInstance $ClassName is not supported under Wine (ni-wine profile); returning nothing.")
}

function Get-WmiObject {
    [CmdletBinding()]
    param(
        [Parameter(Position = 0)] [string]$Class,
        [Parameter(Position = 1)] [string[]]$Property,
        [string]$Namespace, [string]$Filter, [string]$Query, [string[]]$ComputerName
    )
    if (-not $Class -and $Query -match '(?i)\bfrom\s+(\w+)') { $Class = $Matches[1] }
    if ($Class -ieq 'Win32_Process') { return Get-WineProcessList }
    [Console]::Error.WriteLine("WARNING: Get-WmiObject $Class is not supported under Wine (ni-wine profile); returning nothing.")
}

Set-Alias gwmi Get-WmiObject
Set-Alias gcim Get-CimInstance

function Start-Process {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory = $true, Position = 0)] [string]$FilePath,
        [Parameter(Position = 1)] [string[]]$ArgumentList,
        [System.Management.Automation.PSCredential]$Credential,
        [switch]$LoadUserProfile, [switch]$NoNewWindow, [switch]$PassThru,
        [string]$RedirectStandardError, [string]$RedirectStandardInput,
        [string]$RedirectStandardOutput, [hashtable]$Environment,
        [switch]$UseNewEnvironment, [switch]$Wait,
        [string]$WindowStyle, [string]$WorkingDirectory, [string]$Verb
    )
    $PSBoundParameters['FilePath'] = $FilePath.Trim("'", '"')
    Microsoft.PowerShell.Management\Start-Process @PSBoundParameters
}
```

#### 6e. Add the DLL override so Wine uses our powershell.exe
```bash
WINEPREFIX="$HOME/.wine" wine reg add "HKCU\Software\Wine\DllOverrides" \
    /v "powershell.exe" /t REG_SZ /d "native" /f
```

> **Quirk to expect:** `wine powershell -Command '...'` exits 0 but writes
> **nothing to stdout** when run with a shell redirect (`>/tmp/file`). This is
> a known Wine console bug (49780) and does **not** affect Native Access — NA
> reads PowerShell's output via a child pipe, not a shell redirect. Don't be
> fooled into thinking the install failed.

### 6f. Download and run the Native Access installer
```bash
curl -L -o Native-Access_2.exe \
    "https://storage.googleapis.com/ni-assets/downloads/Native-Access_2.exe"
WINEPREFIX="$HOME/.wine" wine Native-Access_2.exe    # GUI — click through
```
With the PowerShell fix in place, the installer no longer loops.

---

## 7. The OAuth login callback (native-access:// URL delivery)

After install, Native Access opens a browser for login. The browser redirects
to a `native-access://authorize?code=...` URL — but Linux has no handler for
that scheme by default, so the callback never reaches NA.

### 7a. Immediate fix (one-time)
Native Access is an **Electron single-instance** app. Launching it a second
time **with the URL as a command-line argument** delivers the URL to the
running instance via its singleton lock (the second instance exits in ~3s):
```bash
WINEPREFIX="$HOME/.wine" WINEDEBUG=-all wine \
    'C:\Program Files\Native Instruments\Native Access\Native Access.exe' \
    "native-access://authorize?code=PASTE_THE_CODE_FROM_THE_BROWSER_HERE" \
    </dev/null >/dev/null 2>&1
```
> OAuth codes expire fast — do this quickly after the browser shows the
> redirect. The `/dev/null` redirections matter: Electron crashes with
> `open EBADF` if any stdio fd is closed (desktop launchers don't guarantee
> them).

### 7b. Permanent handler (so it's automatic next time)
Register the `native-access://` scheme on **both** sides.

**Linux desktop handler** (browser → script):
```bash
mkdir -p "$HOME/.local/share/ni-wine" "$HOME/.local/share/applications"
```
`~/.local/share/ni-wine/open-native-access-url.sh`:
```sh
#!/bin/sh
# Handler for native-access:// URLs — forwards to Native Access under Wine.
export WINEPREFIX="${WINEPREFIX:-$HOME/.wine}"
NA_EXE='C:\Program Files\Native Instruments\Native Access\Native Access.exe'
NA_UNIX="$WINEPREFIX/drive_c/Program Files/Native Instruments/Native Access/Native Access.exe"
if [ ! -f "$NA_UNIX" ]; then
    echo "$(date -Is) Native Access.exe not found — skipping" \
        >>"$HOME/.local/share/ni-wine/open-url.log"
    exit 0
fi
export WINEDEBUG=-all
wine "$NA_EXE" "$1" </dev/null >>"$HOME/.local/share/ni-wine/open-url.log" 2>&1
```
```bash
chmod +x "$HOME/.local/share/ni-wine/open-native-access-url.sh"
```
`~/.local/share/applications/native-access-handler.desktop`:
```ini
[Desktop Entry]
Type=Application
Name=Native Access (Wine)
Comment=Handle native-access:// URLs by forwarding to Native Access under Wine
Exec=/home/klaborda/.local/share/ni-wine/open-native-access-url.sh %U
MimeType=x-scheme-handler/native-access;
NoDisplay=true
```
```bash
update-desktop-database "$HOME/.local/share/applications"
xdg-mime default native-access-handler.desktop x-scheme-handler/native-access
# verify: xdg-mime query default x-scheme-handler/native-access
#   → native-access-handler.desktop
```

**In-Wine HKLM handler** (for Kontakt's "Activate" button, which does
`ShellExecute("native-access://...")` inside the prefix). Write to
`na-fix/native-access-scheme.reg`:
```reg
REGEDIT4

[HKEY_LOCAL_MACHINE\Software\Classes\native-access]
@="URL:native-access"
"URL Protocol"=""

[HKEY_LOCAL_MACHINE\Software\Classes\native-access\shell\open\command]
@="C:\\windows\\system32\\start.exe /unix \"/home/klaborda/.local/share/ni-wine/open-native-access-url.sh\" \"%1\""
```
```bash
WINEPREFIX="$HOME/.wine" wine regedit na-fix/native-access-scheme.reg
# verify: WINEPREFIX="$HOME/.wine" wine reg query "HKLM\Software\Classes\native-access" /s
```

---

## 8. Activation happens automatically on login

Once logged in, **no "Activate" prompt appears** for FM8 or The Grandeur. The
NTK daemon auto-activates any **owned** product whose content is already on
disk. Both were among the user's 57 owned products, so they activated silently.

### How to confirm activation actually happened
Don't trust the absence of a prompt. Check the **daemon log** and the
**registry**:

**Daemon log** — `~/.wine/drive_c/users/Public/Documents/Native Instruments/Logs/NTK/daemon.log`:
```
Successfully activated product 'f1e4c3f3-300a-413f-983e-cb8fb758397e' 'FM8'
Successfully activated product 'e612c6f8-d7ea-428c-ab30-6059c7797d16' 'The Grandeur'
Found 57 products: 57 owned, 3 installed (0 unowned)
```

**Registry** — `HKLM\Software\Native Instruments\<Product>`:
```bash
WINEPREFIX="$HOME/.wine" wine reg query "HKLM\Software\Native Instruments\The Grandeur" /s
# Look for HU + JDX values (RAS2 activation tokens) = activated
```
For The Grandeur this shows `HU`, `JDX`, `ContentDir`,
`ContentVersion=1.2.0`, `Visibility=0x3` — all present = activated.

### Key insight
> "No activate prompt in Native Access" does **not** mean "not activated."
> For older RAS2 Kontakt libraries (e.g. The Grandeur, SNPID 487) and RAS3
> plugins (e.g. FM8, SNPID 275), if you own the product and the content is on
> disk, the NTK daemon auto-activates on login. Always verify via the daemon
> log + registry, not the UI.

---

## 9. Runtime requirement: the NTK daemon (for Kontakt 8 in a DAW)

Kontakt 8 loads fine standalone but **hangs during plugin init in a DAW**
(Reaper shows a timeout) unless the **NTK daemon** is running. The daemon is
a Windows service (`NTKDaemonService`) that Kontakt contacts during init for
license/library info. Native Access starts it automatically; without NA
running, Kontakt 8's bridged init deadlocks waiting for it.

> **Symptom:** Kontakt 8 works standalone but times out / hangs when loaded
> via yabridge in Reaper (or any DAW). Other bridged plugins (FM8, Cthulhu,
> Kick 2, etc.) are unaffected — only Kontakt 8 / Kontakt libraries need the
> daemon.

### 9a. Start the daemon manually (one-time / testing)
```bash
WINEPREFIX="$HOME/.wine" WINEDEBUG=-all wine net start NTKDaemonService &
# verify after ~3s:
pgrep -f "NTKDaemon\.exe"   # → shows the pid
```
The daemon must be started **before** loading Kontakt 8 in the DAW. It can't
be launched directly (`NTKDaemon.exe` dies at the service-controller
handshake) — it has to go through `net start`.

### 9b. Auto-start on login (so you never think about it)
`~/.local/share/ni-wine/start-ntk-daemon.sh`:
```sh
#!/bin/sh
export WINEPREFIX="${WINEPREFIX:-$HOME/.wine}"
LOG="$HOME/.local/share/ni-wine/ntk-daemon.log"
if pgrep -f "NTKDaemon\.exe" >/dev/null 2>&1; then
    echo "$(date -Is) NTK daemon already running — skipping" >>"$LOG"
    exit 0
fi
echo "$(date -Is) starting NTK daemon service..." >>"$LOG"
WINEDEBUG=-all wine net start NTKDaemonService >>"$LOG" 2>&1 &
sleep 3
pgrep -f "NTKDaemon\.exe" >/dev/null 2>&1 \
    && echo "$(date -Is) NTK daemon is running" >>"$LOG" \
    || echo "$(date -Is) WARNING: NTK daemon did not start" >>"$LOG"
```
```bash
chmod +x ~/.local/share/ni-wine/start-ntk-daemon.sh
```
`~/.config/autostart/ni-ntk-daemon.desktop`:
```ini
[Desktop Entry]
Type=Application
Name=NI NTK Daemon (Wine)
Comment=Start the NTK daemon so Kontakt 8 / NI libraries load in DAWs via yabridge
Exec=/home/klaborda/.local/share/ni-wine/start-ntk-daemon.sh
NoDisplay=true
X-GNOME-Autostart-enabled=true
```
The script is idempotent (skips if the daemon is already up) and non-blocking
(backgrounded, output to a log), so it's safe in a desktop autostart.

### 9c. If the daemon won't start
- **"version mismatch"** from `net start`: another Wine build is already
  running in the prefix (a DAW with plugins open). Close it first — the
  daemon must be started by the same Wine build that owns the prefix.
- **Daemon from another prefix:** the NTK daemon listens on fixed localhost
  ports; a daemon left running by a *different* Wine prefix would answer
  with that prefix's licenses. Kill it (`WINEPREFIX=<that prefix> wine net
  stop NTKDaemonService`, or `kill` the pid) before starting this one's.
- **Stale boost::interprocess locks** under
  `C:\ProgramData\boost_interprocess\*\*.lock` can make the daemon spend
  5-minute timeouts per product. Delete lock files no process holds open.
- Daemon logs: `C:\users\Public\Documents\Native Instruments\Logs\NTK\daemon.log`

---

## 10. End-to-end state (what you get)

| Product | Location in prefix | yabridge bridge | Activated |
|---------|--------------------|-----------------|:---------:|
| FM8 (VST2) | `C:\Program Files\Native Instruments\VSTPlugins 64 bit\FM8.dll` | `~/.vst/yabridge/FM8.so` | ✅ |
| FM8 FX (VST2) | `...\FM8 FX.dll` | `~/.vst/yabridge/FM8 FX.so` | ✅ |
| Kontakt 8 (VST3) | `C:\Program Files\Common Files\VST3\Kontakt 8.vst3` | `~/.vst3/yabridge/Kontakt 8.vst3/` | (host) ⚠️ needs NTK daemon (§9) |
| Kontakt 8 (standalone) | `C:\Program Files\Native Instruments\Kontakt 8\Kontakt 8.exe` | — | (host) |
| The Grandeur (library) | `C:\users\Public\Documents\The Grandeur Library\` | loads inside Kontakt 8 | ✅ |

**To use:** rescan plugins in your DAW → FM8 appears directly; Kontakt 8
appears → load it → open `The Grandeur.nki` from the library browser.
**Kontakt 8 requires the NTK daemon to be running first** (see §9) or it
hangs during DAW load.

---

## 11. Caveats & known gotchas

- **NTK daemon required for Kontakt 8 in a DAW:** Kontakt 8 loads standalone
  without it (Native Access starts the daemon) but **hangs during bridged
  init in a DAW** if the daemon isn't running. See §9 for the autostart fix.
  This affects Kontakt 8 and Kontakt libraries; FM8 and other non-Kontakt
  plugins are unaffected.
- **RAS2 machine-ID quirk (The Grandeur):** RAS2 libraries are machine-bound
  and validated by Kontakt *at load time*. Under Wine, the machine-ID check
  can occasionally fail even when the `HU`/`JDX` tokens are correctly written,
  making Kontakt show **demo mode** (15-min limit, no save). The activation
  tokens being present is necessary but the only real proof is loading the
  `.nki` once. If demo mode appears, it's a known fixable Wine machine-ID
  issue, not a license problem.
- **Native Access stdout quirk:** `wine powershell -Command '...'` produces
  no captured stdout under a shell redirect (Wine bug 49780). This is
  expected and does not break NA, which reads via a child pipe.
- **UDF mount is unreliable for these ISOs:** Always use `7z x` to extract,
  never `mount`/`udisksctl`, for macOS-DiscRec UDF ISOs — the kernel driver
  hides files.
- **Native Access offline mode:** NA has no offline mode. If
  `api.native-instruments.com` is unreachable it shows "Loading products
  failed," but already-activated instruments/plugins keep working offline.
- **jefrecantuledsma repo is gone:** The `Native-Access-Linux-Compatibility`
  repo (fake powershell.exe via MinGW) returns 404. ni-wine's PowerShell-7
  approach in §6 is the maintained replacement.

---

## 12. Cleanup (after success)

Safe to delete once verified working in your DAW:
- `~/MusicProduction/FM8.iso` (243 MB)
- `~/MusicProduction/The_Grandeur.iso` (5 GB)
- `~/MusicProduction/Kontakt_8_Installer.zip` (1.2 GB)
- `~/MusicProduction/na-fix/` (105 MB) — PowerShell MSI + wrapper exes
- `~/MusicProduction/Native-Access_2.exe` (172 MB)
- `~/MusicProduction/Kontakt8_extracted/` (1.2 GB)
- `~/.wine.backup/` (9.3 GB) — the safety net; delete last, after DAW verification

Keep:
- `~/MusicProduction/KontaktInstallWine/` — small, useful if you ever reinstall Kontakt 8
- The permanent `native-access://` handler (§7b) — needed for future logins

---

## 13. Reference / credits

- [HeapHeapHooray/KontaktInstallWine](https://github.com/HeapHeapHooray/KontaktInstallWine) —
  MSI patcher that makes the Kontakt 8 installer work under Wine
- [selimbucher/native-instruments (ni-wine)](https://github.com/selimbucher/native-instruments) —
  source of the PowerShell-7 fix, `profile.ps1`, and the URL-handler design
  replicated in §6 and §7
- PowerShell 7 MSI: <https://github.com/PowerShell/PowerShell/releases/tag/v7.4.11>
- Wrapper exes: <https://codeberg.org/Synchro/powershell-wrapper-for-wine>
- Native Access download: <https://www.native-instruments.com/pages/downloads/>
