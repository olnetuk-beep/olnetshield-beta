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
- The phone and TV app signs in once with your dashboard password and fetches updates from your PC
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

## Download

| Platform | Download | Install |
|---|---|---|
| Windows 10/11 | [Server 1.2.8 for Windows](https://github.com/olnetuk-beep/olnetshield-beta/releases/download/pc-v1.2.8/olnetshield-server-1.2.8-windows.zip) | Unzip, right-click `install.bat`, **Run as administrator** |
| Debian, Ubuntu, Zorin | [Server 1.2.8 .deb](https://github.com/olnetuk-beep/olnetshield-beta/releases/download/pc-v1.2.8/olnetshield-server_1.2.8_amd64.deb) | Double-click it, or `sudo apt install ./olnetshield-server_1.2.8_amd64.deb` |
| Raspberry Pi OS (64-bit) | [Server 1.2.8 arm64 .deb](https://github.com/olnetuk-beep/olnetshield-beta/releases/download/pc-v1.2.8/olnetshield-server_1.2.8_arm64.deb) | `sudo apt install ./olnetshield-server_1.2.8_arm64.deb` |
| Any other Linux | [Server 1.2.8 .tar.gz](https://github.com/olnetuk-beep/olnetshield-beta/releases/download/pc-v1.2.8/olnetshield-server-1.2.8-linux.tar.gz) | `tar xzf olnetshield-server-1.2.8-linux.tar.gz && cd olnetshield-server-1.2.8-linux && sudo sh install.sh` |
| Android phone as the blocker (64-bit ARM) | [Server 1.10 APK](https://github.com/olnetuk-beep/olnetshield-beta/releases/download/server-v1.10/OLNET-Shield-Server-1.10.apk) | Allow installs from unknown sources, then open the APK |
| Android phone and Fire TV companion app | [Remote 1.14 APK](https://github.com/olnetuk-beep/olnetshield-beta/releases/download/remote-v1.14/OLNET-Shield-Remote-1.14.apk) | Needs Server 1.2.0 or newer on a PC or Pi. For a Fire TV, use **Find TVs** in the dashboard |

**On a Fire TV or Android device with UnLinked:** add library code **olnetaps** to get both Android apps.

**OLNET Shield Server** is the main program. **OLNET Shield Remote** is the companion app for a PC or Pi server; it cannot sign in to an Android Server.

On a PC or Pi, open **http://localhost:4380** after installing. The setup wizard walks you through the rest. To use the Remote app, turn on Settings > Remote access.

The Windows and Raspberry Pi builds of 1.2.8 have not yet been tested on devices.

SHA-256 checksums:
```
8c71aa20fc9d6e3b3b1f2328bb068560424a331cd36ee074110afdc5e700edc8  olnetshield-server_1.2.8_amd64.deb
4860535b04eaf6d040fd5dd7b924755284f94260e6fbc68aa3ded02d0a9266fc  olnetshield-server_1.2.8_arm64.deb
b3d634cab8576809de08d65c02c564273ed378095a230f19804bc2167097f6f8  olnetshield-server-1.2.8-windows.zip
388e43368b53040c806be8313497889886a2a33436bdae6c74813d78521d10d4  olnetshield-server-1.2.8-linux.tar.gz
ad6d2d4e0baf4da36eab1e7bea2dd457c9dcfc159052136aafe4a64fd1fd56f3  OLNET-Shield-Server-1.10.apk
c231cc83e0b653924f107ed37b1c241f4d2a4145c526a8a1b2c0445a87e13334  OLNET-Shield-Remote-1.14.apk
```

## Screenshots

| VPN | Firewall | Devices |
|---|---|---|
| ![VPN](screenshots/3-vpn.jpg) | ![Firewall](screenshots/4-firewall.jpg) | ![Devices](screenshots/6-devices-phone.jpg) |

## Feedback

Please open an [issue](../../issues) for bugs or ideas, especially if you have a router make that isn't tested yet.

Made by [OLNET](https://olnet.co.uk). Support: info@olnet.co.uk. [Privacy policy](PRIVACY.md). The source code is not public. Beta software, provided without warranty.
