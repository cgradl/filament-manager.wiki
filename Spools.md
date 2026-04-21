# Spools

The Spools page is the core inventory management screen. It shows all your filament spools with their current remaining weight, cost data, and storage details.

---

## Views

Toggle between two layouts using the buttons in the top-right corner:

- **Grid view** — spool cards with a color swatch, progress bar, and key stats
- **Table view** — compact tabular layout with sortable/filterable columns (useful for large inventories)

![Spools grid view](https://raw.githubusercontent.com/cgradl/filament-manager/master/filament_manager/docs/spools1.png)

![Spools table view](https://raw.githubusercontent.com/cgradl/filament-manager/master/filament_manager/docs/spools2.png)

---

## Adding a Spool

Click **Add Spool** and fill in the form:

### Identity
| Field | Description |
|---|---|
| **# (Reference)** | Optional user-assigned ID (1–9999) for your own reference |
| **Brand** | Filament brand (e.g. Bambu Lab, SUNLU) |
| **Material** | Material type (PLA, PETG, ABS, etc.) |
| **Subtype / Subtype 2** | Optional qualifiers (Matte, Silk, CF, etc.) |
| **Color Name** | Human-readable color name (e.g. "Bambu Green") |
| **Color Swatch** | Hex color picker for visual identification |
| **Article No.** | Product article number — links to the [[Filament Catalog]] for auto-fill |

### Weight
| Field | Description |
|---|---|
| **Nominal filament weight** | Label weight of the spool (filament only, excluding the spool body) |
| **Empty spool tare** | Weight of the empty plastic spool (auto-filled from brand config if set in Settings) |
| **Scale reading** | Enter the current total scale reading (filament + spool) to auto-calculate remaining weight |
| **Remaining filament** | Current filament weight — can be set directly or calculated from the scale reading |

### Purchase
| Field | Description |
|---|---|
| **Purchase Price** | Total paid for this spool |
| **Purchase Date** | Date of purchase |
| **Purchase Location** | Shop or supplier |
| **Storage Location** | Physical location (shelf, drawer, etc.) |

### Other
| Field | Description |
|---|---|
| **AMS Slot** | AMS tray currently loaded with this spool (e.g. `ams1_tray2`) — can also be set from **Settings → Printers → AMS Tray Assignment** |
| **Qty** | Number of identical spools to create at once |
| **Notes** | Free-text notes |

---

## Filament Catalog Auto-Fill

If you have entries in the [[Filament Catalog]], you can select one by article number in the **Article No.** field. This auto-fills brand, material, subtype, color name, and color hex — saving time when adding multiple spools of the same product.

---

## Tracking Remaining Weight

There are two ways to update the remaining weight of a spool:

1. **Edit the spool** — enter the new `Remaining filament` value directly, or enter a fresh scale reading to auto-calculate
2. **Automatic deduction** — when filament usage is confirmed after a print, the spool weight is reduced automatically

Every weight change is recorded in the **Weight History** log.

---

## Weight History

Click the **history icon** (clock) on any spool to view the complete audit trail of every weight change:

| Column | Description |
|---|---|
| Date | Timestamp of the change |
| Action | `Auto-deduct`, `Manual print`, `Print deleted`, `Manual edit`, `Correction` |
| Before | Weight before the change (g) |
| Change | Delta in grams (negative = used, positive = restored) |
| After | Weight after the change (g) |
| Print | Name of the associated print job (where applicable) |

### Reversing an Entry

Click **Reverse this entry** on any audit row to add a compensating correction entry that restores the weight to what it was before that change. This is useful if a usage was logged incorrectly.

---

## Filtering and Searching

The search box filters by brand, material, subtype, color name, article number, purchase location, storage location, and notes.

In **Table view**, each column has its own filter input:
- Text columns: substring match
- Percentage columns: supports `=`, `>=`, `<` operators (e.g. `< 20`)
- Weight columns: threshold comparisons in kg
- Price columns: threshold comparisons in €
- Date columns: `DD.MM.YYYY` format

---

## Duplicating a Spool

Use the **Duplicate** action to create an identical copy of a spool (e.g. when adding a second spool of the same filament). The copy starts at full weight — edit it immediately to adjust if needed.

---

## Deleting a Spool

Deleting a spool removes it from inventory. Associated print usage records are retained but will show the spool as unassigned. The weight audit log for the deleted spool is also preserved.

---

## Low Stock Indicator

Spools with remaining percentage below the configured threshold (default 20%) are highlighted with a low-stock indicator and appear in the **Dashboard → Low Stock Alerts** card and the `sensor.filament_manager_low_stock_spools` HA sensor.

The threshold is configured in **Settings → Appearance → Low stock alert threshold**.
