# Dashboard

The Dashboard provides an at-a-glance overview of your filament inventory, costs, and print history.

![Dashboard](https://raw.githubusercontent.com/cgradl/filament-manager/master/filament_manager/docs/dashboard.png)

---

## Summary Stats

Six stat cards are shown at the top:

| Card | Description |
|---|---|
| **Total purchased** | Total filament bought (kg) and total purchase cost (€) |
| **Printed / spent** | Total filament consumed in prints (kg) and associated cost |
| **Available** | Current remaining filament across all active spools (kg) and estimated value |
| **Refill packs** | Shown only when at least one spool is marked as a refill pack — count, weight, and spend for bulk filament bought without a new physical spool |
| **Total spools** | Count of all spools; broken down into active, empty, and low-stock |
| **Total prints** | Number of print jobs logged |
| **Running jobs** | Live status for each print in progress (see below) |

---

## Running Job Card

When a print is active on a connected Bambu printer, a **Running Job** card appears. If you have several printers printing at the same time, each one gets its own card, with the newest print at the top. Each card shows:

- Print name and printer
- Stage (e.g. "printing", "heatbed_preheating")
- Progress (%)
- Remaining time (minutes)
- Current weight estimate (g)
- Active AMS unit and tray

A **Mark as done** button lets you manually close the job if MQTT missed the finish event. Note: manually closing does not calculate filament usage automatically — you will need to log usage manually from Print History.

---

## Charts

Five chart tabs are available under the stats cards:

### Materials
Bar chart showing spool count and current remaining weight (kg) per material type (PLA, PETG, ABS, etc.).

### Cost (€)
Stacked bar chart comparing total purchased cost, filament consumed cost, and remaining value across materials.

### Filament (kg)
Weight breakdown: total purchased vs. printed vs. available, per material.

### Avg Price / Location
Average price per kg by purchase location (Amazon, Aliexpress, etc.). Only shows locations with at least one spool that has both a purchase location and a price set.

### Hours / Printer
Total print hours logged per printer.

### Prints / Day
Timeline bar chart of print jobs per day over the last 30 days.

---

## Low Stock Alerts

Spools below the configured low-stock threshold are listed in a **Low Stock Alerts** card. The threshold is set in **Settings → Appearance → Low stock alert threshold** (default: 20%).

Each alert shows:
- Brand, material, color
- Remaining percentage and weight

---

## AMS Filament Mismatch

If any AMS tray has filament loaded (material reported by the printer) but no spool assigned in inventory, a warning card appears listing the unmatched trays. Use **Settings → Printers → AMS Tray Assignment** to resolve mismatches.

---

## Recent Prints

The last 5 print jobs are shown with name, date, duration, and filament used.

