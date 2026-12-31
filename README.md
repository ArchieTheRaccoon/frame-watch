# FrameWatch

**Wake your Steam Frame and SteamVR opens. Let it sleep and SteamVR closes.**

A small tray app for Windows and Arch Linux. It pings your Frame and starts or stops SteamVR to match. SteamVR then connects on its own, because it automatically tries the wirelessly linked headset you used last.

[**⬇ Windows**](../../releases/latest/download/FrameWatch_Windows.zip) · [**⬇ Arch Linux**](../../releases/latest/download/FrameWatch_ArchLinux.zip)

## Before you start

- Install Steam and SteamVR
- Link your Frame wirelessly and connect it once. It must be the last wireless headset you used.

## Install

### Windows

Extract the zip, move `FrameWatch.ps1` to `C:\Tools\` (create the folder if needed), then run in Command Prompt:

```bat
conhost.exe --headless powershell.exe -ExecutionPolicy Bypass -File "C:\Tools\FrameWatch.ps1"
```

### Arch Linux

Extract the zip, open a terminal in the extracted `FrameWatch_ArchLinux` folder, then run:

```bash
sudo pacman -S --needed python-pyqt6 iputils
mkdir -p ~/.local/bin
cp framewatch.py ~/.local/bin/
python ~/.local/bin/framewatch.py
```

## Use

Right-click the tray icon to toggle **Auto connect** (blue icon = on, gray = off), enable autostart, or exit.

## Not working?

- **Always "asleep":** check that `ping frame` works while the headset is awake. If not, put your Frame's IP address in `$Headset` (Windows) or `HEADSET` (Linux) at the top of the script, then restart FrameWatch.
- **SteamVR connects to the wrong headset:** connect your Frame once manually.

---

*Unofficial project, not affiliated with Valve.*
