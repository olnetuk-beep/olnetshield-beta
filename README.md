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

## Download

Get the latest files from **[Releases](../../releases/latest)**.

| Platform | File | Install |
|---|---|---|
| Windows 10/11 | `olnetshield-<version>-windows.zip` | Unzip, right-click `install.bat`, **Run as administrator** |
| Linux (x86-64) | `olnetshield-<version>-linux.tar.gz` | `tar xzf olnetshield-*-linux.tar.gz && cd olnetshield-*-linux && sudo sh install.sh` |
| Raspberry Pi (64-bit Pi OS) | same Linux file (includes arm64) | same as Linux |
| Android / Fire TV companion | `OLNET-Shield-<version>.apk` | Allow installs from unknown sources, then open the APK |

Then open **http://localhost:4380** on that computer. The setup wizard walks you through the rest. To manage it from your phone, turn on Settings > Remote access.

## Screenshots

| VPN | Firewall | Devices |
|---|---|---|
| ![VPN](screenshots/3-vpn.jpg) | ![Firewall](screenshots/4-firewall.jpg) | ![Devices](screenshots/6-devices-phone.jpg) |

## Feedback

Please open an [issue](../../issues) for bugs or ideas, especially if you have a router make that isn't tested yet. Each release lists SHA-256 checksums so you can check your download.

Made by [OLNET](https://olnet.co.uk). Support: info@olnet.co.uk. The source code is not public. Beta software, provided without warranty.
