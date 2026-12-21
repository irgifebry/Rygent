# Rygent

**Rygent** is a self-hosted system monitor for your PC. A lightweight agent runs on your computer (Linux or Windows), serves live system metrics through a local web dashboard and a token-protected REST API, and exposes everything to your phone over a Cloudflare Tunnel. The **Android client** pairs with the agent by scanning a QR code and gives you CPU, RAM, disk, network, processes, storage health, alerts and analytics from anywhere.

## Components

| Component | Platform | Stack | Branch |
|-----------|----------|-------|--------|
| Rygent Agent | Linux | Python, Flask, psutil, Tkinter | [`Linux`](https://github.com/irgifebry/Rygent/tree/Linux) |
| Rygent Agent | Windows | Python, Flask, psutil, Tkinter, PyInstaller | [`Windows`](https://github.com/irgifebry/Rygent/tree/Windows) |
| Rygent Mobile | Android | Kotlin, Jetpack Compose, Hilt, Retrofit, Room | [`Android`](https://github.com/irgifebry/Rygent/tree/Android) (default) |

## How it works

1. **Agent** – collects metrics with `psutil` and serves them via Flask: `/api/system`, `/api/storage/*`, `/api/analytics/*`, power actions (shutdown/reboot/suspend), process control and agent lifecycle. Every endpoint is protected by an auth token.
2. **Tunnel** – a Cloudflare Tunnel (`cloudflared`) exposes the local server securely, with no port forwarding or public IP required.
3. **Pairing** – the agent GUI shows a QR code containing the tunnel URL and auth token. The Android app scans it, saves the device, and polls the API for dashboards, charts, logs and alerts.
4. **Android client** – also discovers agents on the local network over UDP, runs background polling with WorkManager, and keeps device history in Room.

## Features

- Live CPU, RAM, disk and network metrics with historical charts
- Storage health (SMART), disk I/O and large-file finder
- Process list with the ability to kill a process
- Power controls: shutdown, reboot, suspend
- Alerts, analytics history and logs
- Local web dashboard plus a desktop GUI (Tkinter) with system tray
- Secure remote access through Cloudflare Tunnel with token authentication
- Android app with QR pairing, UDP discovery and background monitoring service

## Getting started

### Android app
1. Download the latest `.apk` from [Releases](https://github.com/irgifebry/Rygent/releases).
2. Install it on your device (allow installs from unknown sources).
3. Launch the app and pair with your PC by scanning the QR code shown by the agent.

See the [Android README](https://github.com/irgifebry/Rygent/blob/Android/README.md) for details.

### Linux agent
```bash
git clone -b Linux https://github.com/irgifebry/Rygent.git
cd Rygent
chmod +x installer.sh
sudo ./installer.sh
```
See the [Linux README](https://github.com/irgifebry/Rygent/blob/Linux/README.md) for details.

### Windows agent
```text
git clone -b Windows https://github.com/irgifebry/Rygent.git
cd Rygent
pip install -r requirements.txt
python main.py
```
Or double-click `run_agent.bat`. See the [Windows README](https://github.com/irgifebry/Rygent/blob/Windows/README.md) for details, including how to build a standalone `.exe` with `build_exe.bat`.

## Repository layout

Each platform lives on its own branch:

- `Android` (default) – Android client
- `Linux` – Linux agent
- `Windows` – Windows agent
- `main` – this project overview

Clone the branch you need, e.g. `git clone -b Linux https://github.com/irgifebry/Rygent.git`.

---

*Built to simplify system monitoring anywhere, anytime.*
