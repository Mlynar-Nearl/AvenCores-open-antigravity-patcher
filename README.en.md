# 🔑 Open AG Patcher

<p align="center">
  <a href="README.md">Русский</a> | <a href="README.en.md">English</a> | <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" alt="Python">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-blue?style=for-the-badge" alt="GPL-3.0 License"></a>
</p>

Open-source patcher for **Antigravity 2.0**, **Antigravity IDE**, **Antigravity CLI (`agy`)** and the **Google Antigravity VS Code extension**: removes regional restrictions without a VPN and without changing your Google account region. Open-source analogue of the paid "Antigravity IDE without VPN" utility.

> This is the English edition of the README. The Russian original ([README.md](README.md)) remains the most detailed reference; this document covers everything needed to install, use, and understand the patches, including the new CLI 1.5.x dual-gate support.

## ⚠️ What the patcher can and cannot fix

The patcher only modifies **local files**. Server-side decisions made by Google's API are out of its reach:

| Error | Cause | Can the patcher help? |
|---|---|---|
| `Eligibility Check` screen / `Account ineligible` / `Eligibility check failed:` | Local client-side eligibility gate | ✅ Yes — this is what the patch removes |
| HTTP 400 `User location is not supported for the API use` | Google detected an unsupported location (IP/session) | ⚠️ Partially — IDE patch bypasses `isGoogleInternal`; you may still need a supported-region exit IP or a different account |
| HTTP 403 `SUBSCRIPTION_REQUIRED` / `You do not have a valid license (#3501)` / `Agent execution terminated due to error` | Account license/entitlement on Google's side | ❌ No — use an account from a supported region or buy a subscription |
| HTTP 500 `Internal error encountered` | Account state on Google's side | ❌ No — switch account (preferably a supported region or paid subscription) |
| HTTP 429 `RESOURCE_EXHAUSTED` | Quota binding in local app data | ⚠️ Reset the app data folder (fresh tokens/config), optionally restore chats from backup — see the Russian README for full per-OS guides |

**Important:** even with the patch applied, your traffic must exit from a supported region (e.g. via proxy/VPN). The patch removes the *client's* check, not Google's *server-side* location/account validation.

## 🌟 Features

- Automatic discovery of Antigravity 2.0, Antigravity IDE, Antigravity CLI (`agy`) and the Google Antigravity VS Code extension (standard paths + Windows registry).
- **Antigravity CLI patch** — removes the "Eligibility Check" screen **and** the OAuth-path eligibility gate in the `agy`/`agy.exe` Go binary via byte signatures (x86-64 and ARM64), with backup and restore.
- **Antigravity Manager patch** — forces `hasValidAuth=true` in the `language_server` backend binary (x86-64 / ARM64 byte signatures).
- **Antigravity IDE patch** — bypasses the `isGoogleInternal` check in `main.js`.
- **VS Code extension patch** — guards `extension.js` against re-downloading the backend binary and disables release-channel change detection, then patches the downloaded `~/.gemini/bin/antigravity` binary with the agy patch.
- Backups before every change; stale backups auto-refresh after app updates.
- **Atomic binary replacement on POSIX** (`tempfile.mkstemp` + `os.replace`): a running process does not block the patch, permissions/owner are preserved, symlinks are refused.
- macOS: ad-hoc re-signing of modified `.app` bundles and binaries, quarantine removal.
- Update checker, colored console output, automatic privilege elevation (UAC on Windows, `sudo` offer on Linux/macOS).

## 🚀 Usage

1. Close Antigravity IDE / Antigravity 2.0 (for the CLI patch, closing `agy` is recommended but not required on POSIX).
2. Run the patcher (it requests elevation when needed):

```bash
cd source
python main.py
```

3. Pick an action from the menu:

| Menu item | Description |
|---|---|
| **PATCH** | |
| `1` Antigravity IDE patch | Patch `main.js` (bypass region lock) |
| `2` Antigravity 2.0 patch | Patch the `language_server` backend binary |
| `3` Antigravity CLI (agy) patch | Patch the `agy`/`agy.exe` binary (eligibility gates) |
| `4` Antigravity VS Code Patch | Patch `extension.js` + the `~/.gemini/bin` binary (requires patched Antigravity 2.0 first) |
| **RESTORE** | |
| `5`–`8` | Restore IDE / 2.0 / CLI / VS Code extension from backup |
| **TOOLS** | |
| `9` Check for updates | Check GitHub for a new patcher release |
| `10` Open GitHub repository | Open the project page |
| `11` Select custom path | Point at an app folder or file manually |
| `12` About program | Version/author info |
| `0` Exit | |

Explicit path examples:

```bash
# Windows
python main.py "C:\Users\<user>\AppData\Local\agy\bin\agy.exe"
# Linux
python main.py /usr/local/bin/agy
python main.py ~/.local/bin/agy
# macOS
python3 main.py /Applications/Antigravity.app
python3 main.py /usr/local/bin/agy
```

### macOS notes

- No official prebuilt macOS binary — run from source (`python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt`) or build with PyInstaller (see the Russian README).
- Patching inside `/Applications` requires `sudo`; `~/Applications` does not.
- Modified `.app` bundles are automatically re-signed ad-hoc (`codesign --force --deep --sign -`) — Hardened Runtime Electron apps will not launch otherwise. Requires Xcode Command Line Tools.
- If you hit `Operation not permitted`: grant Full Disk Access to your terminal and/or `sudo xattr -rd com.apple.quarantine <app>`.

## ❓ What exactly changes

### Antigravity IDE (`main.js`)

`resetIsTierGCPTos(),this.XXX.isGoogleInternal` → `resetIsTierGCPTos(),true` — activates the internal access path unconditionally. VS Code cache folders (`CachedData`, `Code Cache/js`) are cleared so the IDE recompiles the patched JS. Reversible via `main.js.bak`.

### Antigravity Manager (`language_server`)

Byte-signature patch in the compiled backend binary:
- **x86-64:** `cmp byte ptr [rax+8], 0` → `mov byte ptr [rax+8], 1` + NOPs (`c6 40 08 01 90 90`).
- **ARM64:** `ldrb w3,[x0,#8]; tbz w3,#0,skip` → `mov w3,#1; strb w3,[x0,#8]` (`23 00 80 52 03 20 00 39`).

`hasValidAuth` is forced to `true`. Restore via **RESTORE → `6`**.

### Antigravity CLI (`agy`) — dual-gate x64 patch (CLI 1.5.x)

`agy` is a compiled Go binary, so patching happens **at the machine-code level** via unique byte signatures. Starting with CLI 1.5.x the eligibility check is compiled **twice** on x64 — patching only one site leaves the other blocking. The patcher applies **all** matching gates:

#### Gate 1 — "Eligibility Check" screen (`IneligibilityFromResult`)

```asm
test rax, rax              ; 48 85 c0            ; auth result == nil?
je   eligible              ; 0f 84 xx xx xx xx   ; nil → GOOD
cmp byte ptr [rax+8], 0    ; 80 78 08 00         ; eligibility flag
jne  eligible              ; 0f 85 xx xx xx xx   ; flag != 0 → GOOD
call failure_builder       ; e8 xx xx xx xx      ; BAD
```

Fix: replace `cmp byte ptr [rax+8],0` with `test rax,rax` + `NOP` (`48 85 c0 90`, signature offset +9). `rax` is guaranteed non-null here, so the following `jne` always selects "eligible".

ARM64 variants are covered by dedicated gates (`w1` classic/macOS tails, `w2` inline screen check and `w4` helper check for CLI 1.2.7+); `MultiGate.resolve_all` patches **every** matching site. See the Russian README for the full ARM64 instruction sequences.

#### Gate 2 — OAuth path "Account ineligible" (`handleAuthResult.func1`, x64, CLI 1.5.x)

Gate 1 silences the screen, but conversations remain blocked with `Account ineligible` / `Eligibility check failed:` in the logs (`server_oauth.go`, `printmode.go`). The second gate was located via xref of the `Account ineligible: %s` string (recipe in `test-agy/AGENTS.md`); exactly one match in linux-x64 1.5.18:

```asm
test rax, rax              ; 48 85 c0            ; auth result == nil?
jne  err_path              ; 0f 85 xx xx xx xx   ; != nil → BAD
test rcx, rcx              ; 48 85 c9            ; IneligibleInfo == nil?
je   eligible              ; 0f 84 xx xx xx xx   ; nil → GOOD
cmp byte ptr [rcx+8], 0    ; 80 79 08 00         ; "do not block" flag
jne  eligible              ; 0f 85 xx xx xx xx   ; flag != 0 → GOOD
; BAD: failure builder
```

Fix: replace `cmp byte ptr [rcx+8],0` with `test rcx,rcx` + `NOP` (`48 85 c9 90`, signature offset +18). After the `je`, `rcx` is guaranteed non-null, so `jne` always selects "eligible".

Verified end-to-end on 1.5.18 (linux-x64): `agy --print` replies normally; total diff vs the pristine binary is **8 bytes** (4 per gate).

> **CLI auto-update:** `agy` self-updates in the background by default, which overwrites the patch. Launch with `AGY_CLI_DISABLE_AUTO_UPDATE=1` and re-apply the patch after any manual update. If a new build reshapes the check (signature not found), follow the new-gate recipe in `test-agy/AGENTS.md`.

#### Common steps & safety

- Backup `agy.agybak` / `agy.exe.agybak` is created before writing; stale backups (app auto-updated) are refreshed automatically.
- POSIX writes are atomic (temp file + `fsync` + `os.replace`), preserving permissions/owner; a running `agy` does not block the patch. Windows writes in place. macOS binaries are re-signed ad-hoc.
- If a signature is not found (unknown/unsupported build), the patcher **refuses to patch** and changes nothing.
- Every patch is validated: non-negative offset, within file bounds, file size unchanged. Symlinks are refused.
- Multiple identical signature matches (Go can duplicate functions) are all patched.
- Restore via **RESTORE → `7`**.

### Google Antigravity VS Code extension

> Requires Antigravity 2.0 installed **and patched first** (`PATCH → 2`).

Two changes in `extension.js`:
1. **Re-download guard** — after `[INSTALL] Checking Antigravity releases...`, an injected block returns the existing binary path immediately, skipping version check and re-download.
2. **Channel-change check disabled** — `const isChannelChanged = false;` so the extension does not force a re-download that would overwrite the patched binary.

Then the downloaded `~/.gemini/bin/antigravity` (or `agy`) binary gets the agy patch. Backup: `extension.js.vscodebak`; restore via **RESTORE → `8`**; reload the VS Code window afterwards.

## ⚙️ Requirements

- Python 3.x; dependency: `packaging`
- Windows (registry discovery + UAC), Linux (`dpkg`/`rpm`/`package.json` version detection, sudo), macOS (`package.json`, ad-hoc codesign via Xcode CLT)
- Minimum versions: Antigravity 2.0 `2.5.0`, Antigravity IDE `2.1.1`
- CLI gates verified on: x64 Windows / Intel macOS / **Linux x64 1.5.18 (both gates, end-to-end)**; ARM64 Apple Silicon macOS (incl. 1.2.7+ reshaped checks)

## 🛠️ Building

```bash
cd source
python3 -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
# Windows
pyinstaller --onefile --uac-admin --icon=icon.ico --name="Open_AG_Patcher_Windows" --noupx --clean --version-file=version.txt main.py
# Linux
pyinstaller --onefile --icon=icon.ico --name="Open_AG_Patcher_Linux" --hidden-import=packaging --hidden-import=packaging.version --hidden-import=packaging.specifiers --hidden-import=packaging.requirements main.py
# macOS (Universal2)
pyinstaller --onefile --name="Open_AG_Patcher_macOS" --target-arch universal2 --hidden-import=packaging --hidden-import=packaging.version --hidden-import=packaging.specifiers --hidden-import=packaging.requirements main.py
```

## Project structure

- `source/main.py` — entry point (privilege check + CLI launch)
- `source/patcher/` — modular patcher core:
  - `cli.py` — console menu; `constants.py` — versions/regexes
  - `utils/` — console colors, admin rights, file hashing, atomic binary replacement (`atomic.py`)
  - `ide/` — Antigravity IDE (`main.js`) discovery & patching
  - `agy/` — Antigravity CLI (`agy`) byte-signature patching (Gate 1 + Gate 2 x64, ARM64 gates)
  - `manager/` — Antigravity Manager (`language_server`) patching
  - `vscode/` — VS Code extension (`extension.js`) + `~/.gemini/bin` binary patching
- `test-agy/` — release-compatibility tests + `AGENTS.md` recipe for finding gates in new builds

# 📜 License & attribution

GPL-3.0 — full text in [`LICENSE`](LICENSE). Parts of this project are based on [eligibility-antigravity-patcher](https://github.com/QNIX-Dev/eligibility-antigravity-patcher) (MIT), integrated with attribution preserved.

---
# 💰 Support the author
+ **SBER**: `2202 2050 1464 4675`
