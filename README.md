# OLNET Shield Server (beta)

**Ad blocking, VPN and firewall for your whole home network.** OLNET Shield Server runs on your own PC or Raspberry Pi and protects every device in the house: phones, TVs, consoles and laptops, with nothing to install on each one.

> ⚠️ **Beta software.** It changes your network settings. If anything goes wrong, use **Settings > Restore my internet** in the dashboard, or run `olnetshield restore` (Linux: with `sudo`; Windows: `restore-my-internet.bat`).

![Dashboard](screenshots/2-dashboard.jpg)

## What it does

- Blocks ads, trackers, malware, phishing and scam sites for every device (HaGeZi and StevenBlack lists, updated daily)
- Live connection speed and a built-in speed test, with history, scheduled tests and a warning when your line slows down
- Per-device parental controls: adult filter, safe search, bedtime, block a device
- WireGuard home VPN with QR codes for phones, or a privacy VPN config (e.g. Proton) for the PC
- Per-program firewall (Linux and Windows), off by default
- Router setup: sets the DNS on Huawei HiLink 4G routers for you (tested on a B525); ASUS and OpenWrt supported but not yet tested on real hardware; guides for other makes
- "Restore my internet" undoes every change it made
- Opens in its own window (`olnetshield gui`), from the Programs menu or the desktop icon
- The phone and TV app updates itself from your PC, and the dashboard password is asked once
- Private by design: it all runs on your own equipment, and browsing logs can be turned off ([privacy policy](PRIVACY.md))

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

## Download (version 1.0.0)

| Platform | Download | Install |
|---|---|---|
| Windows 10/11 | [olnetshield-1.0.0-windows.zip](https://github.com/olnetuk-beep/olnetshield-beta/raw/main/downloads/olnetshield-1.0.0-windows.zip) | Unzip, right-click `install.bat`, **Run as administrator** |
| Debian, Ubuntu, Zorin, Raspberry Pi OS (64-bit) | [olnetshield_1.0.0_amd64.deb](https://github.com/olnetuk-beep/olnetshield-beta/raw/main/downloads/olnetshield_1.0.0_amd64.deb) · [arm64 (Pi)](https://github.com/olnetuk-beep/olnetshield-beta/raw/main/downloads/olnetshield_1.0.0_arm64.deb) | Double-click it, or `sudo apt install ./olnetshield_1.0.0_amd64.deb`. Removing it with `sudo apt remove olnetshield` puts your network back first. |
| Any other Linux | [olnetshield-1.0.0-linux.tar.gz](https://github.com/olnetuk-beep/olnetshield-beta/raw/main/downloads/olnetshield-1.0.0-linux.tar.gz) | `tar xzf olnetshield-1.0.0-linux.tar.gz && cd olnetshield-1.0.0-linux && sudo sh install.sh` |
| OLNET Shield Remote, the Android / Fire TV app | [OLNET-Shield-1.0.0.apk](https://github.com/olnetuk-beep/olnetshield-beta/raw/main/downloads/OLNET-Shield-1.0.0.apk) | Allow installs from unknown sources, then open the APK. For a Fire TV, use **Find TVs** in the dashboard to install it for you. |

The PC and Pi downloads are **OLNET Shield Server**, the main program. The APK is **OLNET Shield Remote**, the companion app for your phone or TV.

Then open **http://localhost:4380** on that computer. The setup wizard walks you through the rest. To manage it from your phone, turn on Settings > Remote access.

SHA-256 checksums:
```
329a952fead306b1d7ee495db2071a4cc028913ce5ffa47f261c5dea7ace9add  olnetshield_1.0.0_amd64.deb
121a6dce5fea89730ae2f6bd91b33403b419d0688e36d54f8ebd506efd750af2  olnetshield_1.0.0_arm64.deb
9be60fa7060091d5291174f8e72d8d2d322ee4bacc72226b3f5ba19b33e29871  olnetshield-1.0.0-windows.zip
d49a73f1187c83e6e85de4f9635571f2f903268ab9d62615f79382f2e2c1620b  olnetshield-1.0.0-linux.tar.gz
c151ffd721dd4d5c2f890b97bbabd82b7d2516a90df8ebb52ecbcd7dd2a34d60  OLNET-Shield-1.0.0.apk
```

## Screenshots

| VPN | Firewall | Devices |
|---|---|---|
| ![VPN](screenshots/3-vpn.jpg) | ![Firewall](screenshots/4-firewall.jpg) | ![Devices](screenshots/6-devices-phone.jpg) |

## Feedback

Please open an [issue](../../issues) for bugs or ideas, especially if you have a router make that isn't tested yet.

Made by [OLNET](https://olnet.co.uk). Support: info@olnet.co.uk. [Privacy policy](PRIVACY.md). The source code is not public. Beta software, provided without warranty.
