# HA Sensors

Filament Manager automatically pushes three sensor entities to Home Assistant via the Supervisor States API. No configuration in HA is required — the entities appear automatically once the add-on is running.

---

## The Three Sensors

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

## Update Timing

Sensors are pushed to HA:

- **On add-on startup** (approximately 10 seconds after start, to allow the database to finish initializing)
- **Every 30 seconds** (periodic refresh)
- **Immediately after** a print job closes
- **Immediately after** a spool weight changes
- **Immediately after** the low-stock threshold is changed in Settings
- **Immediately when HA restarts** — the add-on subscribes to the `homeassistant_started` event via WebSocket and re-creates all three sensors the moment HA comes back online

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

---

## Sensor Not Appearing in HA?

- Make sure `homeassistant_api: true` is set in the add-on config (it is by default — don't change it)
- Check the add-on log for lines like `ha_publisher: pushed sensor.filament_manager_*`
- If HA was just restarted, the sensors reappear within seconds via the WebSocket event listener
- If the add-on itself was just started, allow up to 15 seconds for the initial push

See [[Troubleshooting]] for further diagnostics.
