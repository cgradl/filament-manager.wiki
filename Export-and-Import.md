# Export and Import

All data transfer functions are in **Settings → Export / Import**, split across four tabs.

---

## Filament Manager (Full Backup)

### Export

Click **Export Data** to download a JSON file containing:

- All spools
- All print jobs and their filament usage records
- All projects and their print assignments (including test-print flags)
- Printer configurations (including accumulated standby energy)
- All settings lists (brands, materials, subtypes, locations, brand weights, filament catalog)
- User preferences (timezone, currency, country, low-stock threshold)

The file is named `filament_manager_export.json`.

### Import

Click **Import Data** and select a previously exported JSON file. Import is **additive** — existing records are never deleted or overwritten:

- Spools, projects, and print jobs that already exist are recognised and skipped, so importing the same file twice does not create duplicates
- Print-to-project links are remapped correctly, including test-print flags
- Printer configs are skipped if a printer with the same serial already exists; standby energy is restored for new configs
- Settings list items (brands, materials, etc.) are skipped if the same name already exists
- Filament catalog entries are deduplicated by article number (if set) or by brand + material + color name

> **Note:** Duplicate detection relies on timestamps preserved in the export file. Very old exports created before this feature may still import spools as new entries.

---

## Spools (CSV)

### Export

Click **Export Spools as CSV** to download a comma-delimited CSV with all spool fields including computed `remaining_pct` and `price_per_kg`. Compatible with Excel (UTF-8 BOM is included).

Columns exported: `id`, `custom_id`, `brand`, `material`, `subtype`, `subtype2`, `color_name`, `color_hex`, `color2_hex`, `color3_hex`, `color4_hex`, `diameter_mm`, `initial_weight_g`, `current_weight_g`, `spool_weight_g`, `remaining_pct`, `purchase_price`, `price_per_kg`, `purchased_at`, `purchase_location`, `storage_location`, `article_number`, `ams_slot`, `notes`

### Import

Click **Import Spools CSV** and select a CSV file (comma or semicolon delimited, UTF-8 or Excel UTF-8 BOM).

Import behavior:
- If the row has an `id` that matches an existing spool → **update** that spool
- If the row has no `id` or an unknown `id` → **create** a new spool
- Only the columns present in the file are touched — you can delete columns you don't want to change before importing, and the missing fields keep their current values
- New rows need at least a filled `initial_weight_g`; rows without it are skipped (an empty `current_weight_g` defaults to the initial weight)

This makes the CSV import suitable for bulk editing: export, modify in Excel, re-import to update.

---

## Bambu Cloud

Import your recent print history directly from Bambu Lab Cloud without needing a printer connected via MQTT. Useful for:
- Retroactively importing older prints
- Migrating from a fresh install

Click **Import from Bambu Cloud**. The app fetches your most recent tasks from the Bambu task API and creates print records for any that don't already exist (matched by Bambu task ID). Prints that are already in the database are skipped.

> Requires an active Bambu Cloud connection (Settings → Cloud Config).

---

## Experimental (Spoolman)

### Export for Spoolman

Click **Export for Spoolman** to download a JSON file in Spoolman's native spool response format. This can be used with standard Spoolman import tools.

The export contains:
- A deduplicated `filaments` array (one entry per unique brand + material + color + diameter combination)
- A `spools` array with each spool linked to its filament type, including `archived`, `location`, and `article_number`

> This export is one-way and experimental. Spoolman's import format may change.

### Import from Spoolman

Click **Import from Spoolman** and select a Spoolman JSON export file. This lets you migrate an existing Spoolman inventory into Filament Manager.

**How to get the Spoolman export file:**
- In the Spoolman web UI, go to **Settings → Export** and download the JSON export
- Or fetch it directly from the Spoolman API: `GET /api/v1/export/spools?fmt=json`

**What gets imported:**

| Spoolman field | FM field |
|---|---|
| `filament.vendor.name` | Brand |
| `filament.material` | Material |
| `filament.name` | Color name |
| `filament.color_hex` | Color (hex) |
| `filament.article_number` | Article number |
| `filament.weight` / `initial_weight` | Nominal weight |
| `filament.diameter` | Diameter |
| `remaining_weight` | Remaining weight |
| `spool_weight` | Empty spool tare |
| `price` | Purchase price |
| `location` | Storage location |
| `comment` / `lot_nr` | Notes |
| `archived` | Archived flag |

**What is not imported:** print history (Spoolman has no print records), AMS slot assignments, subtypes, purchase date, purchase location, custom reference number.

Import is **additive** — existing FM spools are never modified. Spoolman IDs are not preserved; new FM IDs are assigned. Running the import twice on the same file will create duplicate spools.

---

## Tips

- **Before updating** to a major new version, export a full backup first
- **Moving to a new HA instance?** Export full backup → install add-on on new instance → import the backup
- **Bulk-editing spools?** Export spool CSV → edit in Excel → import back (rows with matching IDs are updated)
