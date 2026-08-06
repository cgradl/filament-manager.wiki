# Spools

The Spools page is the core inventory management screen. It shows all your filament spools with their current remaining weight, cost data, and storage details.

---

## Views

The toolbar at the top of the page — including the view toggle, archive toggle, and **Add Spool** button — stays visible while scrolling, so you can add or switch views without scrolling back to the top.

Toggle between two layouts using the buttons in the top-right corner:

- **Grid view** — spool cards with a color swatch, progress bar, and key stats
- **Table view** — compact tabular layout with sortable/filterable columns (useful for large inventories)

### Configurable Columns (Table view)

Click the **Columns** button (grid icon) in the filter row to show or hide individual columns. Your selection is saved automatically and persists across sessions. The **Brand**, **Color**, **Remaining %**, and **Actions** columns are always visible.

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
| **Color 2–4 (optional)** | Additional hex color fields for multicolor filaments (silk duo, marble, gradient); shown as extra color dots in the spool list; not used in AMS matching |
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
| **Purchase Price** | Total paid for this spool — both `11.59` and `11,59` are accepted; the field shows your configured currency next to it |
| **Purchase Date** | Date of purchase |
| **Refill Pack** | Check this when the entry is bulk filament bought without a new physical spool (e.g. refilling filament for a spool you already own), as opposed to a normal purchase that includes one. Shown as a badge on the spool and broken out separately on the Dashboard |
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
- Price columns: threshold comparisons in your configured currency
- Date columns: `DD.MM.YYYY` format

---

## Duplicating a Spool

Use the **Duplicate** action to create an identical copy of a spool (e.g. when adding a second spool of the same filament). The copy starts at full weight — edit it immediately to adjust if needed.

---

## Archiving a Spool

Use the **Archive** action (box icon) to retire a spool without deleting it. Archived spools are hidden from the main inventory view, excluded from AMS auto-match suggestions, and do not count towards low-stock alerts.

To see archived spools, click **Show archived** in the toolbar. Each archived spool is shown dimmed with an "Archived" label. Use the **Unarchive** button to restore it to the active inventory.

Archived spools are included in JSON and CSV exports so their history is preserved.

---

## Deleting a Spool

Deleting a spool removes it from inventory. Associated print usage records are retained but will show the spool as unassigned. The weight audit log for the deleted spool is also preserved.

---

## Low Stock Indicator

Spools with remaining percentage below the configured threshold (default 20%) are highlighted with a low-stock indicator and appear in the **Dashboard → Low Stock Alerts** card and the `sensor.filament_manager_low_stock_spools` HA sensor.

The threshold is configured in **Settings → Appearance → Low stock alert threshold**.

---

## AMS Auto-Match — How the Matching Logic Works

The auto-match feature (available under **Settings → Printers → AMS Tray Assignment**) suggests which spool in your inventory corresponds to the filament physically loaded in each AMS tray. There are two ways to trigger it:

- **Sparkle button (✦)** next to a single tray — finds the best spool for that specific slot
- **Auto-match all** button in the AMS unit header — runs the match for every visible tray in sequence

### Step 1 — What data comes from the printer

Before any matching can happen, the printer must have reported filament data for the tray via MQTT. Each tray sends:

- **Material** — a string like `PLA`, `PETG`, or `PETG HF` (includes subtype when known)
- **Color** — a hex value like `#FF5733`

If a tray has not yet reported either of these values (e.g. it is empty or the printer has not sent an update since it was loaded), no match is attempted and the sparkle button is greyed out.

### Step 2 — Building the candidate pool

The app searches your entire spool inventory for spools that satisfy **all** of the following conditions:

| Condition | Detail |
|---|---|
| **Material matches** | The tray's material matches either the spool's base material alone (`PETG`) or the spool's material + subtype combined (`PETG HF`). The comparison is case-insensitive. |
| **Color matches** | The tray's hex color and the spool's hex color are identical after stripping the `#` prefix, truncating to 6 characters (ignoring any alpha channel), and upper-casing. |
| **Has filament left** | The spool's current weight is greater than 0 g. |
| **Not archived** | Archived spools are never considered. |
| **Not already assigned elsewhere** | Spools currently assigned to another tray in the same printer are excluded, so the same physical spool cannot be suggested for two slots at once. |

If no spool passes all conditions, the button shows grey (no match) and no assignment is made.

### Step 3 — Tie-breaking when multiple spools qualify

When more than one spool matches the material and color, the following rules are applied in order:

1. **Lowest remaining weight first** — the spool with the least filament left is preferred. This implements a FIFO-like strategy: use up partial spools before opening fresh ones.
2. **Oldest purchase date** — if two spools have exactly the same remaining weight, the one purchased earlier is preferred (first in, first out by calendar date). Spools with no purchase date are sorted last.

### Step 4 — Multi-tray assignment (Auto-match all)

When matching all trays in one go, the app processes them in slot order and builds an exclusion list as it goes:

- Before the loop starts, all spools already assigned to trays on **other AMS units** of the same printer are added to the exclusion list.
- Each time a match is found and assigned, that spool's ID is added to the exclusion list for subsequent trays.

This means that if you have two identical trays (same material and color) the best candidate is assigned to the first tray, and the next-best candidate is assigned to the second tray — the same spool is never suggested twice.

### Practical example

Suppose you have three PETG HF Silver spools in inventory:

| Spool | Remaining | Purchased |
|---|---|---|
| A | 800 g | 2024-01-10 |
| B | 320 g | 2024-03-05 |
| C | 320 g | 2023-11-20 |

Your AMS has two PETG HF Silver trays loaded. Auto-match all would assign:

- **Tray 1** → Spool C (320 g, oldest purchase date wins the tie with B)
- **Tray 2** → Spool B (320 g, next lightest after C is excluded)

Spool A (800 g, fullest) is left unassigned — it will be suggested if a third silver tray is added.

### When a match turns green

The per-tray sparkle button turns **green** when the spool already assigned to that tray is already the optimal match (i.e. it is the spool the algorithm would choose anyway). No action is needed — the assignment is correct. It turns **amber** when a better spool exists but is not yet assigned.
