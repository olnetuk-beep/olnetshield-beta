# Privacy policy

**OLNET Shield, and the OLNET Shield app for Android and Fire TV.** Last updated 6 December 2026.

## The short version

OLNET Shield runs on **your own computer** — a Windows PC, a Linux PC or a Raspberry Pi in your home. Your browsing stays on that machine. **OLNET does not collect, receive or store any of it.** There are no accounts, no analytics and no tracking in the software or the app.

## What stays on your equipment

- Every website lookup from every device on your network, and whether it was blocked
- The names, types and addresses of devices on your network
- Your settings: allow and block lists, per-device rules, bedtimes, firewall rules
- Speed test history, if you use the speed test
- The VPN keys for your own devices

All of this is kept in `/var/lib/olnetshield` on Linux or `C:\ProgramData\OLNETShield` on Windows, readable only by that computer's administrator. You can delete it at any time by uninstalling. Browsing logs can be switched off entirely in **Settings > Privacy**, and turning them off deletes the log.

## What leaves your network, and where it goes

| What | Where | Why, and your control |
|---|---|---|
| Website lookups that are not blocked | The DNS servers you choose (Cloudflare 1.1.1.1, Quad9 9.9.9.9 and Google 8.8.8.8 by default) | This is how any internet connection works. You can change these to any servers you prefer, including your own. |
| Blocklist downloads | GitHub (HaGeZi and StevenBlack lists) | Once every 24 hours. It downloads a list of domains; it sends nothing about you. |
| Hardware maker list | wireshark.org | Monthly, so devices can be shown by brand. It sends nothing about you. |
| Speed tests | Cloudflare's public speed test servers | Only when you press the button or schedule a test. Turn it off in the Speed tab and nothing is ever sent. |
| Pro licence checks | Polar (polar.sh), our payment provider | Only if you buy Pro. Your licence key and your box's device ID are sent so the key can be checked. Free users contact nothing. |
| App update checks | Your own PC, on your own network | The Android app asks your PC whether a newer version exists. It never contacts OLNET or any third party for this. |

The device ID used for Pro is a value derived from your computer's machine ID. It identifies the machine a licence belongs to. It is not linked to you, your name or your browsing.

## What the Android and Fire TV app does

The app is a companion for the software on your own computer. It holds the VPN settings for your home network and shows your dashboard. It has no accounts, no adverts, no analytics and no third-party trackers.

- **VPN:** the connection goes to your own computer and nowhere else. OLNET operates no VPN servers and can see no traffic.
- **Camera:** used only when you choose to scan a setup QR code. No image is stored or sent.
- **Install permission:** used only to install updates downloaded from your own PC. Android asks you to confirm every install.
- **Start on boot:** used only to switch the VPN back on if you asked for that.

## Children

The software includes parental controls for a parent to use on their own network. It is not directed at children and collects nothing from anyone.

## Your data rights

Because we hold no data about you, there is nothing for us to show, correct or delete. The only exception is if you buy Pro or email us: payment records are held by Polar under their own privacy policy, and we keep your email while we answer you.

## Changes and contact

If this policy changes, the date at the top changes with it. Questions, or anything here that is not clear: info@olnet.co.uk

---

OLNET, Lincolnshire, United Kingdom — [olnet.co.uk](https://olnet.co.uk)
