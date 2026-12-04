# Installation Guide

Download the latest build from the [Appcules Store](https://appcules.com/#store) or the project's [releases](https://github.com/appcules/toolcrate/releases).

## Windows

1. Download the setup `.exe` (or the `.msi`).
2. Double-click it and follow the prompts. The installer is per-user — no admin rights needed — and adds a Start menu entry and an uninstaller.
3. **SmartScreen note:** ToolCrate is not yet code-signed, so Windows may show "Windows protected your PC". Click **More info → Run anyway**. This is expected for new, unsigned software; signing is on the roadmap.

Requires WebView2, which ships with Windows 11 and current Windows 10.

## macOS

1. Download the `.dmg`, open it, and drag ToolCrate to Applications.
2. **Gatekeeper note:** the app is not yet notarized, so the first launch may be blocked. Right-click the app → **Open** → **Open** to allow it. (Or: System Settings → Privacy & Security → "Open Anyway".)

## Linux

- Debian/Ubuntu: `sudo apt install ./ToolCrate_0.1.0_amd64.deb`
- Fedora/RHEL: `sudo dnf install ./ToolCrate-0.1.0-1.x86_64.rpm`
- In WSL2 with WSLg, the .deb installs the same way and ToolCrate appears in the Windows Start menu.

## Uninstalling

Use your OS's normal app removal (Windows: Settings → Apps; macOS: drag to Trash; Linux: your package manager). ToolCrate stores nothing outside the app itself — no accounts, no caches of your files.