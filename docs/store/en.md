# Almighty Power Panel

## Short description

Watches the UPS and shuts Windows down safely before the battery runs out.

## Description

A UPS gives a few minutes when the power goes out. If nobody is there, the computer still dies when the battery is empty, with lost work or damaged files. Power Panel watches the UPS all the time and closes Windows cleanly when the battery is low. It also keeps a history of power failures and energy use. It is for a computer, home server or small office on a UPS.

## Features

- Safe shutdown when the battery is low or the UPS stops answering while on battery.
- Battery level, runtime, power draw, energy and cost at a glance.
- Notification rules by email or HTTP, with delay and rate limits.
- UPS over USB HID, serial (Megatec/Q1, APC Smart), SNMP (RFC 1628, APC) and NUT.
- Local history of events and energy use.
- Light and dark theme, sharp at 125 % and 150 % scale.
- Six languages: Portuguese, English, Spanish, French, German and Italian.

## Privacy

- No telemetry. Data stays on the computer.
- The app connects only to the UPS, to the services configured for messages and to GitHub for updates.
- By default, a new version is downloaded and installed automatically once a day, after checksum and signature checks, never on UPS battery. Off: About > Automatic check.
- Passwords and tokens are encrypted with Windows.
- A problem report is shown before it leaves, without addresses, names, paths or secrets. Attached files are not changed.

## Requirements

- Windows 10 or 11. No administrator rights needed.
- A UPS with USB, serial, SNMP or NUT.
- Free for personal use. All rights reserved; commercial use is not allowed.

## What's new in 0.9.2

- A file held by another program is retried instead of failing.
- A setting whose save failed is saved again later.
- A change of the computer clock no longer moves the shutdown time.
