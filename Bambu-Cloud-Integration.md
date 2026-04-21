# Bambu Cloud Integration

Filament Manager connects directly to Bambu Lab Cloud — no third-party Home Assistant integration (like ha-bambulab) is required or supported.

---

## How It Works

### Authentication

When you connect in **Settings → Cloud Config**, the app logs into Bambu Lab's cloud API using your email and password. The access token and credentials are encrypted and stored in the add-on's persistent data volume.

On startup, saved credentials are loaded and the MQTT connection is established automatically — you don't need to log in again after an add-on restart.

### MQTT Connection

After authentication, the app connects to the Bambu MQTT broker (`us.mqtt.bambulab.com:8883` for global accounts) and subscribes to your printer's state topic. The printer pushes state updates continuously.

Key MQTT fields monitored:
- `gcode_state` — current printer state (RUNNING, FINISH, FAILED, IDLE)
- `mc_percent` — print progress (%)
- `mc_remaining_time` — remaining time (minutes)
- `ams.ams[].tray[]` — AMS filament data per slot
- `subtask_name` — the current file/job name

---

## Print Lifecycle

```
Printer idle
    │
    ▼ gcode_state → RUNNING
  ┌─────────────────────────────────────────────────┐
  │  PrintJob created:                              │
  │  • name from designTitle (MakerWorld) or title  │
  │  • start time from cloud task API               │
  │  • AMS snapshot captured                        │
  │  • nozzle diameter, print type stored           │
  └─────────────────────────────────────────────────┘
    │
    ▼ gcode_state → FINISH / FAILED / IDLE
  ┌─────────────────────────────────────────────────┐
  │  PrintJob closed:                               │
  │  • duration calculated                          │
  │  • total weight fetched from cloud task API     │
  │  • per-tray breakdown stored as suggested usages│
  │  • HA sensors updated                           │
  └─────────────────────────────────────────────────┘
```

---

## Print Names

Bambu Lab generates print names from several sources, used in order of preference:

1. **`designTitle`** — the MakerWorld model name (e.g. "Benchy v2"). Most descriptive.
2. **`title`** — the Bambu Slicer job title. Sometimes auto-generated (e.g. "0.2mm layer, 2 walls, 15% infill").
3. **`subtask_name`** — the raw `.3mf` or `.gcode` filename on the SD card, with the extension stripped.

The `designTitle` (original MakerWorld model name) is also stored separately on the print record and shown as a subtitle in the print list when it differs from the display name.

---

## Filament Usage (AMS Detail)

After a print finishes, the app calls the Bambu Cloud **task API** to retrieve per-tray filament consumption (`amsDetailMapping`). This provides:
- Which AMS slot was used
- Grams consumed per slot
- Filament type and color reported by the slicer

This data becomes the **suggested usages** shown in the confirmation dialog. The values come from Bambu's cloud calculation — they are generally accurate but you can adjust them before confirming.

---

## Live Print Status

While a print is running, the Dashboard and Print History show a live status bar (updated every 10 seconds) with stage, progress %, remaining time, weight estimate, and active tray. This data comes from polling the MQTT cache.

---

## Region Selection

| Setting | Broker |
|---|---|
| Global / North America | `us.mqtt.bambulab.com:8883` |
| Europe | `eu.mqtt.bambulab.com:8883` |
| China | `cn.mqtt.bambulab.com:8883` |

Select the correct region when connecting. If unsure, try **Global / North America** first. Signs of wrong region: printer shows as offline, or print events are not detected.

---

## Multiple Printers

Multiple Bambu Lab printers on the same account are all supported. Add each printer under **Settings → Printers**. Each printer gets its own MQTT subscription and independent print tracking.

---

## Crash Recovery

If the add-on restarts mid-print, the app recovers gracefully:

- On the next MQTT message from the printer, the app checks for any open (unfinished) print job in the database
- If an open job exists for the same file, it is reattached to the current print — no duplicate is created
- If the printer is already in FINISH/FAILED/IDLE state, any stale open job is closed automatically
