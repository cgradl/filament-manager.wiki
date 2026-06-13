# Filament Catalog

The Filament Catalog is a master list of filament products — think of it as your personal filament database. Once products are in the catalog, adding new spools is faster because the form auto-fills from the catalog entry.

![Filament Catalog](https://raw.githubusercontent.com/cgradl/filament-manager/master/filament_manager/docs/filamentcatalog.png)

---

## What the Catalog Stores

Each catalog entry holds:

| Field | Description |
|---|---|
| Brand | Manufacturer name |
| Material | Material type (PLA, PETG, etc.) |
| Subtype | Optional qualifier (Matte, Silk, etc.) |
| Subtype 2 | Second optional qualifier |
| Color Name | Human-readable color name |
| Color Hex | Hex color code for visual identification |
| Color 2–4 | Optional extra hex color fields for multicolor filaments (silk duo, marble, gradient); shown as additional color dots in the catalog table; not used in AMS matching |
| Article No. | Product article number (barcode / SKU) |

---

## Using Catalog Entries When Adding Spools

When filling out the spool form, type or scan the **Article No.** in the corresponding field. If the article number matches a catalog entry, the form auto-fills brand, material, subtype, color name, color hex, and any extra color fields (Color 2–4) — you only need to enter the weight and purchase details.

---

## Managing the Catalog

Go to **Settings → Data → Filament Data** to manage catalog entries.

- **Add** — create an entry manually
- **Edit** — update any field on an existing entry
- **Delete** — remove an entry (does not affect existing spools)
- **Filter** — filter by brand and material using the dropdowns, or type in the search box

### Color Hex Validation

The Color Hex field requires a valid 6-digit hex code (e.g. `FF5733`). If the typed value is incomplete or contains invalid characters, the input turns red and the Save / Add button is disabled until the value is corrected. The colour picker always produces a valid value, so errors can only occur when typing manually.

### Propagating Changes to Spools

When you edit a catalog entry, a checkbox appears below the fields:

> ☐ Update all spools with article number "…"

When checked, saving the entry updates every spool in your inventory that shares the same article number. Only the fields you actually changed in this edit are written to the matching spools — fields you did not touch are left exactly as they are. Spool-specific fields (weight, price, location, notes) are never affected.

The checkbox is only available when the catalog entry has an article number. Its state is remembered across edits — if you tick it once, it stays ticked for subsequent edits until you uncheck it.

---

## CSV Import

Bulk-import catalog entries from a CSV file. This is the fastest way to populate the catalog.

Click **Import CSV** and select a file. The CSV should have the following column headers (case-insensitive):

```
Brand, Material, Subtype, Subtype2, Color Name, Color Hex, Article No.
```

Only `Brand`, `Material`, and `Color Name` are required. Rows missing these are skipped.

**Deduplication on import:**
- If the row has an `Article No.` that already exists in the catalog → the row is skipped
- If the row has no article number and the exact `(brand, material, color_name)` combination already exists → the row is skipped

### Compatible Sources

The CSV import accepts:
- Semicolon-delimited files (European Excel format)
- Comma-delimited files
- UTF-8 with or without BOM (Excel saves with BOM — both work)

---

## CSV Export

Click **Export CSV** to download the full catalog as a semicolon-delimited CSV. Open in Excel to edit, then re-import — new article numbers are added, existing ones are skipped.

---

## Tips

- Article numbers are the key to reliable auto-fill — use barcodes or manufacturer SKUs
- If a product comes in multiple colors, create one catalog entry per color
- The catalog is included in the full JSON backup/restore (see [[Export and Import]])
