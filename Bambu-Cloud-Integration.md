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

### AMS HT (N3S) Support

Bambu's N3S/AMS HT units use a different slot-index encoding than standard AMS. Standard AMS encodes the active slot as `ams_id × 4 + slot_id` (0-based); N3S units instead use the raw AMS unit ID directly (values 128–152). Filament Manager handles both encodings, so AMS HT slots are tracked and assigned correctly alongside any standard AMS units on the same printer.

### External Spool

Filament printed from the printer's external spool holder (not from the AMS) is tracked too. The printer reports which filament is set for the external spool, and the cloud task data tells the app when a print used it. If you've assigned a spool to the external holder in **Settings → Printers**, the grams used are suggested for that spool after the print, the same way as for AMS trays. Printers with two external holders (H2D) are supported as well.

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

## Filament Sync (Experimental)

Filament Manager can synchronise your spool inventory with the **Bambu Lab filament library** — the same list you see in Bambu Studio's filament manager.

### Setup

Go to **Settings → Cloud Config** and scroll down to the **Filament Sync** card. You must be connected to Bambu Cloud first.

Choose a **sync mode**:

| Mode | What it does |
|---|---|
| **Off** | Sync is disabled (default) |
| **Bambu → FM** | Import spools from the Bambu filament library into FM |
| **FM → Bambu** | Push your FM inventory to the Bambu filament library |
| **Bidirectional** | Match and sync in both directions |

### How sync works

Clicking **Sync Now…** opens a **review modal** before any changes are made. The app fetches your Bambu filament library, compares it with your local spools, and presents a plan for you to confirm.

The modal has four sections:

**Already linked** — spools that are already paired with a Bambu record. Their weight will be updated automatically.

**Match suggestions** — the app scores each potential local↔Bambu pairing by material, brand, colour, and weight. Suggestions with ≥ 80% confidence are pre-checked; lower-confidence ones are shown unchecked. You can check or uncheck any suggestion before applying.

**Import from Bambu / Push to Bambu** — spools that exist only on one side. Each item has a checkbox so you can pick which ones to create.

**Deleted from Bambu** — local spools whose Bambu record no longer exists. Choose per item: **Archive** (recommended), **Keep** (unlink only), or **Delete**.

Click **Apply** to execute the confirmed plan.

### Linked spools

Once a spool is matched or imported, a **Bambu ID** is stored internally and used to recognise the same spool on future syncs. Linked spools show a small cloud badge in the spool grid and table.

### Automatic weight updates for linked spools

When the sync mode is **Push** or **Bidirectional**, weight changes to a linked spool are sent to the Bambu filament library automatically in the background — no need to run a manual sync. This covers every way a spool's weight can change: editing the spool, logging print usage, automatic deduction after a print, deleting a print (which restores weight), and weight corrections from the history view.

When a linked spool reaches **0 g**, its entry is removed from the Bambu library (Bambu has no archive concept) and the link is cleared locally — the spool itself stays in Filament Manager.

With sync mode **Off** or **Pull**, nothing is ever written to your Bambu library automatically.

### Field mapping

| Bambu Cloud field | FM spool field |
|---|---|
| `filamentVendor` | Brand |
| `filamentType` | Material |
| `color` | Color hex (#RRGGBB) |
| `totalNetWeight` | Initial weight (g) |
| `netWeight` | Current weight (g) |
| `filamentName` | Subtype (the variant beyond the base material, e.g. a custom "Serial" field in BambuStudio) |
| `note` | Notes — with one exception: Bambu has no dedicated color-name field, so pushing a spool with a color name embeds it at the start of the cloud note (`"{color name} — {notes}"`). Importing that same filament back recovers the color name from that pattern instead of leaving it blank; a note that doesn't match the pattern (never written by this app) is left untouched in Notes |

### Notes

- This feature is **experimental**. The Bambu filament API is not publicly documented.
- Archived spools are excluded from all sync operations.
- The full inventory sync (matching, importing, pushing new spools) is always manual via **Sync Now…** — only weight updates for already-linked spools happen automatically, and only in Push or Bidirectional mode.

---

## Crash Recovery

If the add-on restarts mid-print, the app recovers gracefully:

- On the next MQTT message from the printer, the app checks for any open (unfinished) print job in the database
- If an open job exists for the same file, it is reattached to the current print — no duplicate is created
- If the printer is already in FINISH/FAILED/IDLE state, any stale open job is closed automatically
