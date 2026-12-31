Português: [README.pt.md](README.pt.md)

<p align="center"><img src="docs/assets/logo.svg" width="96" alt="Almighty Power Panel logo"></p>

# Almighty Power Panel

**Watch a UPS and shut Windows down safely on power failure.**

It reads the UPS and applies local rules. Data stays on the computer.

Windows 10/11 · No account, no cloud · No telemetry

## Screenshots

![Status](docs/screenshots/en/status.png)
![On battery](docs/screenshots/en/on-battery-dark.png)
![Settings](docs/screenshots/en/settings.png)
![Monitoring](docs/screenshots/en/monitoring.png)

## What it solves

A computer on a UPS still dies when the battery empties, often unnoticed. Power Panel warns, shuts Windows down in time and records the history.

## How it works

1. **Reading.** The UPS is read all the time.
2. **Rules.** Each rule says what to do and when.
3. **Shutdown.** Windows closes cleanly when the battery is low or the UPS stops answering on battery.
4. **History.** Events are stored locally.

## Features

- **Safe shutdown.** Before the battery runs out.
- **One diagram.** Mains, UPS, computer, runtime, energy and cost.
- **Notifications.** Email or HTTP/API, with delay and rate limits.
- **Many models.** USB HID, serial (Megatec/Q1, APC Smart), SNMP and NUT.
- **Local history.** Events and consumption.
- **Comfortable.** Light and dark theme, sharp when scaled.

## Privacy and data

- Data stays on the computer; passwords and tokens are encrypted with Windows (DPAPI).
- Connections: the UPS, the configured services and GitHub for updates.
- A problem report leaves only on request.
- By default, new versions are installed automatically (checked daily; checksum and signature verified; never on UPS battery). No cookies; no token unless one is stored. Off: **About > Automatic check**.

## Languages

The interface lives in plain language files. Anyone can add a missing language without changing the application. Six are included. See [Add a language](docs/manual.md#add-a-language).

## Get it

- Download `AlmightyPowerPanel-<version>.exe` from the [latest release](https://github.com/pmsnascimento/almighty-power-panel/releases/latest). No administrator rights needed.
- Manual: [English](docs/manual.md) · [Português](docs/manual.pt.md)
- Quick start: run the file, connect the UPS and use **Test connection** in **Settings > UPS connection**.

## Licence

Free for personal use. Commercial use, copying and reverse engineering are not allowed. See [LICENSE](LICENSE).

## Technical details

C# · .NET Framework · WinForms · DPAPI · USB HID · Serial · SNMP · NUT
