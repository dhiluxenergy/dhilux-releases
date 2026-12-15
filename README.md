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
Get-FileHash .\DHILUX-Datalogger-Config-Setup-1.0.2.exe -Algorithm SHA256
```

The result must match the checksum in the release notes.

## What's new in 1.0.2

- AI assistant reads any file: PDF (also scanned), Excel, Word, RTF, PowerPoint, OpenDocument, CSV, HTML, JSON, XML, e-mails (.eml, .msg) with their attachments, ZIP archives (every file inside) and photos or screenshots of register tables; other files give the text inside them. Attach several files at once, drop them on the chat or paste a screenshot (Ctrl+V).
- DHILUX AI document agents (online, free with your DHILUX login): the PDF reader reads the whole PDF - text, tables and scanned pages - 6 pages per request, 3 at a time; the picture reader and the text reader use Google Gemini first and the Cloudflare Workers AI models (Llama 4 Scout, GLM-4.7-Flash, Mistral Small) when it is busy.
- The checker keeps only registers whose address and name are found again in your document (rows from pictures are marked), fills in data types, scales, units and word orders a table lacked, and the device profile adds the manufacturer, model and documented default baud rate, data format and slave ID - each with its quote from the document.
- Read with DHILUX AI under a document report reads every register page again; answers for the same file are kept on this computer (no new requests).

Earlier versions (1.0.1, 1.0.0) and their notes are on the [releases page](https://github.com/dhiluxenergy/dhilux-releases/releases).

## What the program does

| | |
|---|---|
| **Connect** | USB cable, the local network (with IP scanner), or remotely over the DHILUX Cloud - add a datalogger once with its IMEI. |
| **Configure** | Communication (RS-485, Ethernet, Wi-Fi, 4G LTE), Servers 1-4 (HTTP/HTTPS, MQTT, TCP, FTP; JSON, CSV or Custom CSV (HTTP POST)), I/O, alerts and SMS, trigger set, system. |
| **Modbus** | Modbus test on RS-485 and Modbus TCP, device database in register blocks (Excel import / export), field device list. |
| **Monitor** | Live status, log monitor, server log, stored data and SD card download, firmware updates. |
| **DHILUX AI** | A chat assistant that reads register maps (PDF, Excel, Word, CSV, HTML, JSON, XML or a photo of the table), builds the device database ("configure this all"), tests configurations and writes them only after your confirmation. |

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

Follow DHILUX on [LinkedIn](https://www.linkedin.com/in/dhilux-energy/) and [Instagram](https://www.instagram.com/dhilux.energy/).

---

<sub>This repository publishes the signed Windows installers of DHILUX Datalogger Config only - the program's source code is private. © DHILUX - Engineering tomorrow's energy.</sub>
