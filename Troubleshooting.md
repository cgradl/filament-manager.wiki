# Troubleshooting

---

## Printer Not Connecting

**Symptom:** Printer shows as offline or no live status data.

1. Check that you're connected to Bambu Cloud — go to **Settings → Cloud Config** and confirm it shows **Connected as \<email\>**
2. Verify the printer was added under **Settings → Printers** with the correct serial number
3. Try a different **region** (Settings → Cloud Config → disconnect → reconnect with a different region). Global, Europe, and China use different MQTT brokers.
4. Check the add-on log (**Settings → Add-ons → Filament Manager → Log**) for MQTT connection errors
5. Restart the add-on

---

## Print Not Detected

**Symptom:** A print finished on the printer but no record appeared in Print History.

- The add-on must be **running** when the print starts. Print detection relies on receiving the MQTT `gcode_state → RUNNING` event. Prints started before the add-on was running or before MQTT connected will not be detected automatically.
- Use **Import from Bambu Cloud** (Settings → Export / Import → Bambu Cloud tab) to retroactively import missed prints.
- For manual logging, use the **Log Print** button in Print History.

---

## AMS Trays Not Showing / Mismatched

**Symptom:** AMS tray assignment shows empty or incorrect filament data.

1. Make sure the printer is connected and online
2. Go to **Settings → Printers**, expand the printer, and click **Sync All** to refresh AMS data from the printer
3. If trays show as unmatched on the Dashboard, use **Auto-match** or manually assign spools to each tray

---

## Filament Usage Not Being Deducted

**Symptom:** Spool weights don't change after a print.

- After a cloud-detected print, a **yellow scale icon** appears on the print row. Click it to open the usage confirmation dialog and save — this is what triggers the deduction.
- If you want deductions to happen automatically without confirmation, enable **Auto-deduct** on the printer in **Settings → Printers**.
- For manually logged prints, make sure **Deduct from spool** is checked in the print form and the spool rows have non-zero gram values.

---

## HA Sensors Not Appearing

**Symptom:** `sensor.filament_manager_*` entities don't exist in Home Assistant.

1. Check the add-on log for lines containing `ha_publisher: pushed sensor.filament_manager_*` — if they're present, HA received the push
2. If the lines are absent, check for `ha_publisher: DB query failed` or `push_ha_state` errors
3. Make sure the add-on config has `homeassistant_api: true` (default — do not change)
4. The initial push happens ~10 seconds after startup. If HA was just restarted, sensors reappear within seconds via the WebSocket event listener.
5. After a fresh HA restart, check the add-on log for `ha_publisher: homeassistant_started received` to confirm the event listener is working

---

## Incorrect Timezone or Currency

**Symptom:** Dates show in the wrong timezone, or costs show with the wrong currency symbol.

Go to **Settings → Appearance → Regional Settings** and set manual overrides for timezone, currency, and country. These take precedence over the values inherited from Home Assistant.

---

## Data Loss / Accidental Import

**Symptom:** Imported a backup and now have duplicate spools or prints.

Import is additive — duplicates cannot be automatically undone. Options:
1. Restore from a backup taken before the import (if you have one)
2. Manually delete the duplicate spools and prints

To avoid this in future: take a backup export before doing any import.

---

## App Not Loading / White Screen

1. Clear your browser cache and hard-reload (Ctrl+Shift+R or Cmd+Shift+R)
2. Check the add-on log for Python startup errors
3. Restart the add-on

---

## General Log Access

Go to **Settings → Add-ons → Filament Manager → Log** in Home Assistant to view the full application log. The log includes:
- Database migration status on startup
- MQTT connection and print event messages
- Bambu Cloud API call results
- HA sensor push confirmations
- Any errors

For detailed debugging, look for lines prefixed with the module name (e.g. `print_monitor`, `bambu_cloud_client`, `ha_publisher`).

---

## Reporting a Problem

If you can't resolve an issue using the steps above, please open a bug report on GitHub:

**[github.com/cgradl/filament-manager/issues](https://github.com/cgradl/filament-manager/issues)**

When reporting, include:
- A description of what you expected vs. what happened
- The relevant lines from the add-on log (**Settings → Add-ons → Filament Manager → Log**)
- Your add-on version (shown in the footer of the app)
