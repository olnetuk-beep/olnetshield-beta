# Privacy policy

**OLNET Shield, and the OLNET Shield app for Android and Fire TV.** Last updated 8 December 2026.

## The short version

OLNET Shield runs on **your own computer** — a Windows PC, a Linux PC or a Raspberry Pi in your home. Your browsing stays on that machine. **OLNET does not collect, receive or store any of it.** There are no accounts, no analytics and no tracking in the software or the app. The one thing OLNET does receive is the free trial check described below. The Android Server app runs the same software on a phone.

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
| Free trial check | OLNET's service, hosted on Cloudflare | Only while there is no licence. A scrambled device ID and the trial start date are sent, so reinstalling does not restart the trial. They are kept after the trial ends. |
| Pro licence checks | Polar (polar.sh), our payment provider | Only if you buy Pro. Your licence key and your box's device ID are sent so the key can be checked. No licence key means nothing is sent to Polar. |
| Remote app: VPN location | ipwho.is | Checked automatically when the app opens, when the VPN is switched on or off, and when you press Reset. The service sees your public internet address. |
| Remote app: DNS location | Public lookup services run by Akamai and Google, then ipwho.is | Checked at the same times. They see the address of the DNS server answering you. |
| Remote app: speed test | Cloudflare's public speed test servers | Runs at the same times. It sends and receives test data, which uses some of your data allowance. |
| App update checks | Your own PC, on your own network | The Android app asks your PC whether a newer version exists. It never contacts OLNET or any third party for this. |

The device ID used for Pro is a value derived from your computer's machine ID. It identifies the machine a licence belongs to. It is not linked to you, your name or your browsing.

## What the Android and Fire TV app does

The Remote app is a companion for the software on your own computer. It holds the VPN settings for your home network and shows your VPN location, DNS location and speed. It does not show your dashboard. You sign in once with your dashboard password, sent over your home network without encryption. It has no accounts, no adverts, no analytics and no third-party trackers.

- **VPN:** the connection goes to your own computer. OLNET operates no VPN servers and can see no traffic.
- **Install permission:** used only to install updates downloaded from your own PC. Android asks you to confirm every install.
- **Start on boot:** used only to switch the VPN back on if you asked for that.

## Children

The software includes parental controls for a parent to use on their own network. It is not directed at children and collects nothing from anyone.

## Your data rights

We hold no names or browsing data. We do hold the scrambled device ID and trial start date from the trial check; email us about them. If you buy Pro or email us, payment records are held by Polar under their own privacy policy, and we keep your email while we answer you.

## Changes and contact

If this policy changes, the date at the top changes with it. Questions, or anything here that is not clear: info@olnet.co.uk

---

OLNET, Lincolnshire, United Kingdom — [olnet.co.uk](https://olnet.co.uk)
