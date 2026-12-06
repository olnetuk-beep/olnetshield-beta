# OLNET Shield (beta)

**Ad blocking, VPN and firewall for your whole home network.** OLNET Shield runs on your own PC or Raspberry Pi and protects every device in the house: phones, TVs, consoles and laptops, with nothing to install on each one.

> ⚠️ **Beta software.** It changes your network settings. If anything goes wrong, use **Settings > Restore my internet** in the dashboard, or run `olnetshield restore` (Linux: with `sudo`; Windows: `restore-my-internet.bat`).

![Dashboard](screenshots/2-dashboard.jpg)

## What it does

- Blocks ads, trackers, malware, phishing and scam sites for every device (HaGeZi and StevenBlack lists, updated daily)
- Per-device parental controls: adult filter, safe search, bedtime, block a device
- WireGuard home VPN with QR codes for phones, or a privacy VPN config (e.g. Proton) for the PC
- Per-program firewall (Linux and Windows), off by default
- Router setup: sets the DNS on Huawei HiLink 4G routers for you (tested on a B525); ASUS and OpenWrt supported but not yet tested on real hardware; guides for other makes
- "Restore my internet" undoes every change it made
- Private by design: it all runs on your own equipment, and browsing logs can be turned off

## Free and Pro

| | Free | Pro |
|---|---|---|
| Ad, tracker, malware and scam blocking for every device | ✅ | ✅ |
| "Why was this blocked?", allow and block lists, Restore my internet | ✅ | ✅ |
| Parental controls and per-device rules | | ✅ |
| Home VPN and privacy VPN (WireGuard) | | ✅ |
| Per-program firewall | | ✅ |
| Android and Fire TV app | | ✅ |
| Price | Free | **£3 a month or £25 a year** |

Every install gets a **30-day Pro trial**, no card needed. Early users get **50% off the first year** with code **EARLY50**.

**[Buy Pro](https://buy.polar.sh/polar_cl_UfBUbmAFqDQWT7xCilCf8yhmHLvGQW8eLf8Eo26oZQs)**. Each key works on one device (the PC or Pi that runs OLNET Shield). To move it, use Remove licence in Settings first.

## Download (version 0.11.0)

| Platform | Download | Install |
|---|---|---|
| Windows 10/11 | [olnetshield-0.11.0-windows.zip](https://github.com/olnetuk-beep/olnetshield-beta/raw/main/downloads/olnetshield-0.11.0-windows.zip) | Unzip, right-click `install.bat`, **Run as administrator** |
| Linux (x86-64) and Raspberry Pi (64-bit Pi OS) | [olnetshield-0.11.0-linux.tar.gz](https://github.com/olnetuk-beep/olnetshield-beta/raw/main/downloads/olnetshield-0.11.0-linux.tar.gz) | `tar xzf olnetshield-0.11.0-linux.tar.gz && cd olnetshield-0.11.0-linux && sudo sh install.sh` |
| Android / Fire TV app | [OLNET-Shield-0.1.4.apk](https://github.com/olnetuk-beep/olnetshield-beta/raw/main/downloads/OLNET-Shield-0.1.4.apk) | Allow installs from unknown sources, then open the APK. For a Fire TV, use **Find TVs** in the dashboard to install it for you. |

Then open **http://localhost:4380** on that computer. The setup wizard walks you through the rest. To manage it from your phone, turn on Settings > Remote access.

SHA-256 checksums:
```
dadfbb5f4cb283566550f5a973c9e548a82ed1fe62e68e23686503fe11079995  olnetshield-0.11.0-windows.zip
846a906ca8f848bab29bfd1ce48ce092ae6360b057975400088481ca99c8317d  olnetshield-0.11.0-linux.tar.gz
df88bd5b32a8388e2157ccce49ba0525aba76c652a50cc9b7c055998bbf613ce  OLNET-Shield-0.1.4.apk
```

## Screenshots

| VPN | Firewall | Devices |
|---|---|---|
| ![VPN](screenshots/3-vpn.jpg) | ![Firewall](screenshots/4-firewall.jpg) | ![Devices](screenshots/6-devices-phone.jpg) |

## Feedback

Please open an [issue](../../issues) for bugs or ideas, especially if you have a router make that isn't tested yet.

Made by [OLNET](https://olnet.co.uk). Support: info@olnet.co.uk. The source code is not public. Beta software, provided without warranty.
