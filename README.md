<p align="center">
  <img src="assets/dhilux-logo.jpg" alt="DHILUX" width="160">
</p>

<h1 align="center">DHILUX Datalogger Config</h1>
<p align="center"><b>Set up, test and monitor DHILUX DLGW 4G LTE 1104 dataloggers - on site or from anywhere.</b></p>

<p align="center">
  <a href="https://github.com/dhiluxenergy/dhilux-releases/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/dhiluxenergy/dhilux-releases?label=latest&color=e2a93b"></a>
  <img alt="Windows 10 / 11" src="https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--bit)-0b0e10">
  <a href="https://dhiluxenergy.pages.dev"><img alt="Website" src="https://img.shields.io/badge/website-dhiluxenergy.pages.dev-8cc63f"></a>
</p>

<p align="center">
  <a href="https://github.com/dhiluxenergy/dhilux-releases/releases/latest"><b>Download the latest installer</b></a> &nbsp;·&nbsp;
  <a href="https://dhilux.pages.dev"><b>Open the web app</b></a> &nbsp;·&nbsp;
  <a href="https://dhiluxenergy.pages.dev"><b>DHILUX website</b></a> &nbsp;·&nbsp;
  <a href="mailto:dhilux.energy@gmail.com"><b>Support</b></a>
</p>

<p align="center">
  <img src="assets/app-home.webp" alt="DHILUX Datalogger Config - Home" width="900">
</p>

## Download and install

1. Open the **[latest release](https://github.com/dhiluxenergy/dhilux-releases/releases/latest)** and download
   `DHILUX-Datalogger-Config-Setup-<version>.exe`.
2. Run it - **no administrator rights** are needed (Windows 10 or 11, 64-bit).
3. Log in with your DHILUX account (username and password). Your settings, dataloggers and device types are loaded on
   every computer.

Installed programs **update themselves**: when a new version is published, *Update x.y.z* appears in the top bar. The
program checks the DHILUX signature and the SHA-256 checksum before it installs; your account, settings and registered
dataloggers are kept.

### Check a download (optional)

Each release lists the SHA-256 checksum of its installer. In PowerShell:

```powershell
Get-FileHash .\DHILUX-Datalogger-Config-Setup-3.4.3.exe -Algorithm SHA256
```

The result must match the checksum in the release notes.

## What's new in 3.4.3

- Drag to resize on more pages: the side panels of Home, Modbus test, Config files and the device type editor (block list) get wider or narrower when you drag the gap between the columns. Every drag edge (menu, AI assistant, side panels) now shows a grip; double-click it for the standard width.
- Many users at the same time: the DHILUX Cloud now counts only wrong passwords per network, so many people in one office or on one mobile network can log in together (tested with 45 logins at once). Repeated wrong passwords are still blocked per user name and per network.
- No supplier names in the app: the remote access server is shown as the DHILUX Cloud remote access server.
- DHILUX website: Settings → Updates and about → DHILUX website (https://dhiluxenergy.pages.dev) – product, software, downloads, documentation and contact.

Earlier versions and their notes: [all releases](https://github.com/dhiluxenergy/dhilux-releases/releases).

## What the program does

| | |
|---|---|
| **Connect** | USB cable, the local network (with IP scanner), or remotely over the DHILUX Cloud - add a datalogger once with its IMEI. |
| **Configure** | Communication (RS-485, Ethernet, Wi-Fi, 4G LTE), Servers 1-4 (HTTP/HTTPS, MQTT, TCP, FTP; JSON, CSV or CSV form POST), I/O, alerts and SMS, trigger set, system. |
| **Modbus** | Modbus test on RS-485 and Modbus TCP, device database in register blocks (Excel import / export), field device list. |
| **Monitor** | Live status, log monitor, server log, stored data and SD card download, firmware updates. |
| **DHILUX AI** | A chat assistant that reads register maps (PDF, Excel, CSV), prepares and tests configurations and writes them only after your confirmation. |

<p align="center">
  <img src="assets/app-device-database.webp" alt="Device database" width="440">
  <img src="assets/app-assistant.webp" alt="DHILUX AI assistant" width="440">
</p>

## Documentation

[User Guide](https://dhiluxenergy.pages.dev/docs/DHILUX-User-Guide.pdf) ·
[Remote Access Guide](https://dhiluxenergy.pages.dev/docs/DHILUX-Remote-Access-Guide.pdf) ·
[AI Assistant Guide](https://dhiluxenergy.pages.dev/docs/DHILUX-AI-Assistant-Guide.pdf) ·
[Data Format Guide](https://dhiluxenergy.pages.dev/docs/DHILUX-Data-Format-Guide.pdf)

## Support

Write to **[dhilux.energy@gmail.com](mailto:dhilux.energy@gmail.com)** - please include the IMEI of the datalogger.

---

<sub>This repository publishes the signed Windows installers of DHILUX Datalogger Config. © DHILUX - Engineering tomorrow's energy.</sub>
