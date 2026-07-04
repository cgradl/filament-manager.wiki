# HA Sensors

Filament Manager automatically pushes three sensor entities to Home Assistant via the Supervisor States API. No configuration in HA is required — the entities appear automatically once the add-on is running.

---

## The Sensors

### `sensor.filament_manager_pending_usages`

**How many prints are waiting for filament usage confirmation.**

A print is "pending" when it was detected automatically via Bambu MQTT, has finished, and has suggested usages from the cloud task API — but those usages haven't been confirmed yet.

| Attribute | Description |
|---|---|
| `friendly_name` | Filament Manager: Pending Usages |
| `unit_of_measurement` | jobs |
| `icon` | `mdi:scale` |
| `print_jobs` | List of print names awaiting confirmation |

---

### `sensor.filament_manager_low_stock_spools`

**How many spools are below the low-stock threshold.**

The threshold is the percentage configured in **Settings → Appearance → Low stock alert threshold** (default 20%). Only spools with remaining weight > 0 are counted (completely empty spools are not flagged as low-stock).

| Attribute | Description |
|---|---|
| `friendly_name` | Filament Manager: Low Stock Spools |
| `unit_of_measurement` | spools |
| `icon` | `mdi:spool` |
| `threshold_pct` | The currently configured threshold |
| `spools` | List of spool names (brand + material + color) below threshold |

---

### `sensor.filament_manager_total_spools`

**How many spools are currently in active inventory (not archived).**

Archived spools are excluded — this reflects what is actually on your shelf and available for printing.

| Attribute | Description |
|---|---|
| `friendly_name` | Filament Manager: Total Spools |
| `unit_of_measurement` | spools |
| `icon` | `mdi:package-variant` |
| `by_material` | Dict of material → count, e.g. `{PLA: 5, PETG: 2}`, sorted alphabetically |

---

### `sensor.filament_manager_consumed_spools`

**How many spools have been fully used up (current weight = 0 g).**

Counts all spools with zero remaining weight, whether archived or not. This gives you a lifetime count of how many spools your printer has consumed.

| Attribute | Description |
|---|---|
| `friendly_name` | Filament Manager: Consumed Spools |
| `unit_of_measurement` | spools |
| `icon` | `mdi:package-variant-remove` |
| `by_material` | Dict of material → count, e.g. `{PLA: 12, PETG: 3}`, sorted alphabetically |

---

### `sensor.filament_manager_ams_unmatched`

**How many AMS trays have filament loaded but no spool assigned in inventory.**

This sensor helps you catch cases where you've loaded a spool into the AMS but haven't registered it in the app, so filament tracking won't work correctly.

| Attribute | Description |
|---|---|
| `friendly_name` | Filament Manager: Unmatched AMS Trays |
| `unit_of_measurement` | trays |
| `icon` | `mdi:tray-alert` |
| `trays` | List of unmatched tray identifiers (e.g. `My Printer:ams1_tray2 (PLA)`) |

---

### `sensor.filament_manager_last_print`

**The name of the most recently completed print job.**

The state is the print name (up to 200 characters). If no print has completed yet, the state is `–`.

| Attribute | Description |
|---|---|
| `friendly_name` | Filament Manager: Last Print |
| `icon` | `mdi:printer-3d` |
| `printer` | Name of the printer that ran the job |
| `started_at` | ISO 8601 timestamp of when the print started |
| `finished_at` | ISO 8601 timestamp of when the print finished |
| `duration_seconds` | Print duration in seconds |
| `success` | `true` if the print finished successfully, `false` if it failed |
| `total_grams` | Total filament used in grams (across all spools) |
| `total_cost` | Total material + energy cost |
| `energy_kwh` | Energy consumed in kWh (if energy tracking is configured) |
| `url` | Model URL (MakerWorld, Printables, etc.) if set |
| `materials` | List of material names used (e.g. `["PLA", "PETG"]`) |

This sensor is useful for triggering automations when a print completes — for example, sending a Telegram notification with the print name and how much filament was used.

---

### `sensor.filament_manager_printer_<name>_status`

**Current state of each active printer** — one entity is created per printer configured in Settings → Printers. The entity ID is derived from the printer name (lowercased, spaces and special characters replaced by underscores).

For example, a printer named **"My P1S"** → `sensor.filament_manager_printer_my_p1s_status`.

The state reflects the live MQTT data from Bambu Cloud:

| State | Meaning |
|---|---|
| `running` | Print is in progress |
| `idle` | Printer is idle / ready |
| `paused` | Print is paused |
| `finished` | Last print finished successfully |
| `failed` | Last print failed |
| `offline` | No MQTT data received yet (printer may be off or disconnecting) |

| Attribute | Description |
|---|---|
| `friendly_name` | Filament Manager: {printer name} |
| `icon` | `mdi:printer-3d-nozzle` |
| `printer` | Printer name as configured |
| `mc_percent` | Print progress 0–100 (null when idle) |
| `mc_remaining_time` | Estimated remaining time in minutes (null when idle) |
| `subtask_name` | File name being printed (null when idle) |
| `gcode_state` | Raw Bambu gcode_state string (null when offline) |

---

## Update Timing

Sensors are pushed to HA:

- **On add-on startup** (approximately 10 seconds after start, to allow the database to finish initializing)
- **Every 30 seconds** (periodic refresh)
- **Immediately after** a print job closes
- **Immediately after** a spool weight changes
- **Immediately after** the low-stock threshold is changed in Settings
- **Immediately when HA restarts** — the add-on subscribes to the `homeassistant_started` event via WebSocket and re-creates all sensors the moment HA comes back online

---

## Using Sensors in Automations

The list attributes make it easy to use these sensors in HA automations or notifications. Example automation trigger:

```yaml
trigger:
  - platform: numeric_state
    entity_id: sensor.filament_manager_pending_usages
    above: 0
action:
  - service: notify.mobile_app_your_phone
    data:
      title: "Filament Manager"
      message: >
        {{ state_attr('sensor.filament_manager_pending_usages', 'print_jobs') | join(', ') }}
        needs filament usage confirmation.
```

Example low-stock notification:

```yaml
trigger:
  - platform: numeric_state
    entity_id: sensor.filament_manager_low_stock_spools
    above: 0
action:
  - service: notify.mobile_app_your_phone
    data:
      title: "Low filament stock"
      message: >
        Low on: {{ state_attr('sensor.filament_manager_low_stock_spools', 'spools') | join(', ') }}
```

Example print-finished Telegram notification using `sensor.filament_manager_last_print`:

```yaml
trigger:
  - platform: state
    entity_id: sensor.filament_manager_last_print
action:
  - service: notify.telegram
    data:
      message: >
        ✅ Print finished: {{ states('sensor.filament_manager_last_print') }}
        Filament: {{ state_attr('sensor.filament_manager_last_print', 'total_grams') }} g
        ({{ state_attr('sensor.filament_manager_last_print', 'materials') | join(', ') }})
        Cost: €{{ state_attr('sensor.filament_manager_last_print', 'total_cost') }}
```

---

## Sensor Not Appearing in HA?

- Make sure `homeassistant_api: true` is set in the add-on config (it is by default — don't change it)
- Check the add-on log for lines like `ha_publisher: pushed sensor.filament_manager_*`
- If HA was just restarted, the sensors reappear within seconds via the WebSocket event listener
- If the add-on itself was just started, allow up to 15 seconds for the initial push

See [[Troubleshooting]] for further diagnostics.
