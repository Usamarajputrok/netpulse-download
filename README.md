<div align="center">

<img src="images/logo.png" width="112" alt="NetPulse logo">

# NetPulse

**See what your PC does on the internet, and stop what you don't want.**

A network monitor, firewall and VPN client for Windows, in one simple app.

<a href="https://github.com/Usamarajputrok/netpulse-download/releases/latest/download/NetPulse-Setup.exe"><img src="images/download.svg" height="56" alt="Download NetPulse for Windows"></a>

[All versions](https://github.com/Usamarajputrok/netpulse-download/releases) · [Features](#features) · [Screenshots](#screenshots) · [Install](#install) · [Help](#help-and-contact)

<img src="images/traffic.png" alt="NetPulse Traffic page: apps, hosts, traffic types and countries, with a graph of the last hour">

</div>

## Features

| Page | What it does |
|---|---|
| 📈 **Traffic** | See which app uses your internet, which server it talks to and in which country. Live speeds, a graph you can zoom, and history up to one year. |
| 🛡️ **Firewall** | Block an app with one click, incoming or outgoing. Get asked about new apps, keep separate block lists as profiles, or block everything at once. |
| 🔒 **VPN** | Import a WireGuard file from your VPN provider and connect. Shows whether the kill switch is included. |
| 🔀 **Merge** | Use Wi-Fi, cable and phone internet at the same time for browsers and other apps that open many connections. |
| 🔔 **Alerts** | Know when a new app goes online, an app changes, DNS or proxy settings change, or your data plan runs low. |
| 📱 **Devices** | See who is on your network and get told when a new device joins. |
| 🖥️ **System** | Processor, memory, graphics and storage. End running apps and turn off background tasks. |
| 🌍 **Languages** | 15 languages: English, Urdu, Hindi, Arabic, Bengali, Chinese, Spanish, French, German, Portuguese, Russian, Turkish, Indonesian, Japanese and Korean. |

Also included: light and dark look, monthly data limit, CSV export, a VirusTotal check, private mode and automatic updates.

## Screenshots

### Firewall
<img src="images/firewall.png" alt="Firewall page with an allow or block button for each app">

### VPN
<img src="images/vpn.png" alt="VPN page connected to a server">

### Merge
<img src="images/merge.png" alt="Merge page using three internet connections together">

### Alerts
<img src="images/alerts.png" alt="Alerts page listing new apps, new devices and a DNS change">

### Devices
<img src="images/devices.png" alt="Devices page listing everything on the local network">

### System
<img src="images/system.png" alt="System page with processor, memory, graphics, storage and running apps">

### Settings
<img src="images/settings.png" alt="Settings page with data plan, alerts, language and look">

### Languages
<img src="images/languages.png" alt="Language list with a flag next to each of the 15 languages">

### Dark look
<img src="images/dark.png" alt="Traffic page in the dark look">

<sub>The screenshots show sample data.</sub>

## Install

1. [Download NetPulse-Setup.exe](https://github.com/Usamarajputrok/netpulse-download/releases/latest/download/NetPulse-Setup.exe).
2. Open it and follow the steps. Windows asks for admin rights, because reading traffic and blocking apps need them.
3. NetPulse opens by itself. Later versions install automatically; you can turn that off in Settings.

> [!NOTE]
> The setup file has no paid publisher certificate yet, so Windows may show "Windows protected your PC". Download NetPulse only from this page. Each release lists the file's SHA-256, so you can check your copy.

**You need:** 64-bit Windows 10 (version 1809 or newer) or Windows 11, with Microsoft Edge WebView2 (most PCs already have it). The VPN page also needs the free [WireGuard](https://www.wireguard.com/install/) program.

## Privacy

- Your traffic history stays on your PC. There is no account and no tracking.
- NetPulse contacts GitHub to look for new versions.
- To show server names, NetPulse asks your normal DNS server for them.
- The virus check opens VirusTotal in your browser with the file's fingerprint. The file itself is not sent.

## Good to know

- Merge makes many small connections faster. One single download still uses one connection, and games are not merged.
- Parts of Windows cannot be blocked, so your PC keeps working.
- The translations have not been checked by native speakers yet. Tell us if a word is wrong.

## Help and contact

- **Discord:** [Join the Easy Stats server](https://discord.com/invite/3HX3TDa2bd)
- **WhatsApp:** [Send a message](https://wa.me/923182487750)
- **Website:** [easystatsbots.com](https://www.easystatsbots.com/)
- **Found a problem?** [Open an issue](https://github.com/Usamarajputrok/netpulse-download/issues)

## Credits

Country data: [ip-location-db](https://github.com/sapics/ip-location-db) (CC0). Flags: [country-flag-icons](https://gitlab.com/catamphetamine/country-flag-icons) (MIT). WireGuard is a registered trademark of Jason A. Donenfeld. NetPulse is not connected to WireGuard, VirusTotal or the apps shown in the screenshots.

© 2026 Easy Stats. All rights reserved.
