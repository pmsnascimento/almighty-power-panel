# Power Panel user manual

Short summary and install steps are in the [README](../README.md). Pictures use a simulated UPS. A Portuguese version is in [manual.pt.md](manual.pt.md).

## What it does and how it works
Power Panel reads the UPS over USB, serial, SNMP or NUT and shows the state of the mains, the battery and the load in a single diagram. On a power failure, it applies the rules set and shuts Windows down in a controlled way before the battery runs out. It is local: no account, no cloud, no telemetry. The app itself uses the internet for updates (checking, downloading and installing) and for a problem report sent on request; besides that, it talks to the UPS and to the configured services (email and notification rules).

![Status](screenshots/en/status.png)

## Window and tray

- The menu on the left can be collapsed. The state of the UPS is always shown at the top right.
- One click or a double click on the tray icon opens the window; right click shows the state, Open, Settings and Quit.
- With the tray icon, closing the window keeps the app watching the UPS. Without it, the app asks whether to keep
  watching or quit; the choice can be remembered (**Settings > On close**). The Start menu opens the window again.
- Keyboard: Tab moves between controls, arrows change a number or a date, Enter confirms and Esc cancels in dialogs.

## Status, rules and history

The **Status** tab shows the outlet, the UPS and the computer, with the battery level, runtime, power draw, energy and cost. **Rules** has the shutdown and notification rules. **History** has the energy use and the list of events.

![On battery, dark theme](screenshots/en/on-battery-dark.png)

| Rules | History |
|---|---|
| ![Rules](screenshots/en/rules.png) | ![History](screenshots/en/history.png) |

## Settings

Settings are on the **Settings** tab: first the UPS connection, battery and energy, then the suite options (startup,
theme, tray icon, monitoring, notifications and sound). Each one has a `?` with a short explanation. Shutdown and
notification rules are in **Rules**. **Reset**, **Export**, **Import** and **Open folder** are at the bottom of the tab.
The exported file has no passwords, tokens or SNMP communities, and no address, headers or body of HTTP rules.

**Report a problem** (About) shows exactly what would leave the computer, with addresses, names, paths and secrets removed.
The report can be saved as a zip (default), copied, or opened as a new GitHub issue. Sending it directly is off unless
turned on in the form, and needs a token that can create issues. After an unexpected error the form is offered at the
next start.

| Settings | Monitoring |
|---|---|
| ![Settings](screenshots/en/settings.png) | ![Monitoring](screenshots/en/monitoring.png) |

## Monitoring

The **Monitoring** tab has the log (level, size, number of files, retention, open folder, copy diagnostic info) and one
chart with the CPU, memory, disk and disk I/O used by the app, live and for up to 30 days of history. The colours are
fixed, with a colour-blind option.

## Add a language

The language is chosen on the **About** tab. To add a missing one:

1. **Create language** writes the English reference file.
2. In that JSON file, fill in `_code` (short and unique) and `_name` (shown in the list), then translate the texts.
3. Save the file in the `lang` folder of the config folder, or use **Import language**. The import accepts a `.json` file up to 1 MB with the same keys as the reference file and states why a file is refused.

Translations can be sent through Issues.

## Updates

Updates are on the **About** tab, together with a link to the page that lists the other Almighty applications. The tab also shows the update log.

**Automatic check** is on by default. About 20 seconds after start, and then every 24 hours while running, the application asks GitHub for the latest release. A newer version is downloaded and installed without asking, and the application closes and opens again. Conditions:

- the checksum of the download must match the one published with the release;
- the installer must be signed with the same certificate as the running application;
- never while the UPS is on battery or a shutdown is pending.

If a newer version cannot be installed, a notification reports it. To switch the automatic check and installation off, clear **Automatic check** under **About > Updates**.

The buttons work with the option on or off. **Check now** only looks for a new version; **Update** installs the newer version found; **Force update** asks first and installs the latest release again (never an older one).

The requests go to `api.github.com`, and the download comes from GitHub servers. They carry the application name and no cookies. No token is sent unless one is stored for this purpose (Windows Credential Manager entry `AlmightyPowerPanel:github-token`, or one saved by an older version); a stored token is sent to the GitHub API.

![About](screenshots/en/about.png)

## Licence

Free for personal use. Commercial use, copying and reverse engineering are not allowed. See [LICENSE](../LICENSE).
