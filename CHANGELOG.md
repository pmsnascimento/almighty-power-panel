# Changelog

## 0.9.2

- A file held for a moment by another program is retried instead of failing with "access denied".
- The energy history is written with the same safe write and retry as the settings.
- A setting whose save failed is saved again later.
- Shutdown and communication loss deadlines no longer depend on the computer clock, so a time change does not move them.

## 0.9.1

- Sharp at 125 % and 150 % display scale: the app is DPI aware and everything scales with it.
- Release notes are shown as readable text, and reports name the Windows really running.
- Text boxes and lists use the thin scroll bar of the app, and the attached files have a list of its own.
- Shutdown, restart and sign out save the energy history at once; on battery it is saved every minute.
- Quit ends the app within 4 seconds even if something hangs on the way out (it was 15).

## 0.9.0

First release.

- UPS over USB HID, serial (Megatec/Q1, APC Smart), SNMP and NUT, with safe shutdown.
- Status with a moving flow of outlet, UPS and computer, the data link and its protocol, and short tiles.
- Shutdown and notification rules (email or HTTP), history of events and energy, with cost.
- Own window bar with a state badge, collapsible menu and controls drawn by the app, light and dark.
- Settings for the app and for the suite, with export and import.
- Resource monitoring, logs, problem reports and signed updates.
- Portuguese, English, Spanish, French, German and Italian.
- Without the tray icon, closing the window asks whether to keep watching the UPS or quit. The choice can be remembered
  and changed in Settings ("On close").
- Thin scroll bars in the app's own style.
- Status tiles in an even grid that fills the window.
- After a power failure, outlet, UPS and state stay yellow until the battery is full again, then all turn green together.
- Tray icon: the blue bolt with a passing shine and a small state dot; the tooltip says only the app and its state.
- Email server window: every field stays on its own row.
