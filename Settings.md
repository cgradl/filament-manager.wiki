# Settings

The Settings page is divided into five tabs.

---

## Printers

![Settings – Printers](https://raw.githubusercontent.com/cgradl/filament-manager/master/filament_manager/docs/settings1.png)

Manage your Bambu Lab printers and their AMS configurations.

### Adding a Printer

Click **Add Printer** and fill in:
- **Printer Name** — friendly label used throughout the app
- **Device Serial** — select from the dropdown (populated from your connected Bambu Cloud account)
- **AMS Units** — number of AMS units connected to this printer (1–4)

See [[Configuration]] for the full setup flow.

### Editing a Printer

Click the **pencil icon** next to any printer to change its name or AMS unit count.

### Auto-Deduct

Toggle **Auto-deduct filament on print completion** per printer. When enabled, suggested filament usages from the Bambu Cloud task API are applied automatically without a confirmation step. When disabled (default), a yellow icon appears on the print row and you confirm the usage manually.

### Energy Tracking

Each printer can optionally track electricity consumption per print using Home Assistant sensors.

| Field | Description |
|---|---|
| **Energy Sensor** | HA entity ID of a cumulative kWh sensor on the printer's power outlet (e.g. `sensor.shelly_energy_total`) |
| **Electricity Price Sensor** | HA entity ID of a sensor or helper returning the price in €/kWh (e.g. `input_number.electricity_price`) |

When configured, the app reads the energy sensor at print start and again at print end. The difference is stored as kWh consumed for that print. If a price sensor is also configured, the energy cost in € is calculated automatically.

Both fields are optional. You can set just the energy sensor without a price sensor.

### Standby Energy Consumption

When an energy sensor is configured, the app also tracks electricity consumed while the printer is **idle between prints** — power used by the printer's electronics, heated bed cool-down, and any always-on components.

- **Measurement window:** from when a print completes to when the next print begins
- **Paused while offline:** if the printer disconnects from MQTT (powered off or network loss), standby measurement is paused and resumes when the printer reconnects in idle state
- The accumulated standby total is shown under the printer's energy tracking section in Settings
- Click **Reset** to zero the counter (e.g. after a firmware update or if the value looks wrong)

Standby energy is tracked separately from per-print energy and is not included in print cost calculations.

### AMS Tray Assignment

Expand a printer to see its AMS tray assignment table. Each slot shows the material and color currently reported by the printer via MQTT. Use the dropdown to assign a slot to a spool manually, or use the auto-match buttons to let the app find the best candidate automatically.

- **Sparkle button (✦)** next to a tray — suggests and assigns the single best matching spool for that slot
- **Auto-match all** button — runs the match for every tray in the visible AMS unit in one step

The sparkle button is **green** when the currently assigned spool is already the optimal choice, **amber** when a better candidate exists, and grey when no match is found.

For a full explanation of how the matching algorithm selects and ranks candidates, see [[Spools#ams-auto-match--how-the-matching-logic-works]].

### External Spool

Below the AMS trays you'll find an **External Spool** row. This is for the spool hanging on the printer's own spool holder — the one that feeds the printer directly instead of going through the AMS. It is always shown, even if your printer has no AMS at all.

- Pick the spool you put on the external holder from the dropdown, just like for an AMS tray
- If you set the filament type and color for the external spool on the printer's screen (or in Bambu Studio), the row shows it, and the sparkle button can suggest a matching spool
- Printers with two external holders (e.g. the dual-nozzle H2D) show a second row, **Ext 2**, for the left holder

Once a spool is assigned, prints that use the external spool are handled like AMS prints: the filament used is suggested in the **Log Filament Usage** dialog (or deducted automatically if auto-deduct is on).

Note: the printer does not measure how much filament is left on an external spool, so there is no remaining-% value and no weight sync button for it.

---

## Cloud Config

![Settings – Cloud Config](https://raw.githubusercontent.com/cgradl/filament-manager/master/filament_manager/docs/settings4.png)

Configure the Bambu Lab Cloud connection.

- Enter your **email** and **password** and click **Connect**
- If 2FA is required, a code is sent to your email — enter it and click **Verify**
- Once connected you can see all registered devices under **Bambu Lab Devices**
- Click **Disconnect** to log out and stop MQTT connections

See [[Configuration#connect-to-bambu-lab-cloud]] for full details.

---

## Data

![Settings – Data](https://raw.githubusercontent.com/cgradl/filament-manager/master/filament_manager/docs/settings2.png)

Manage the lists that appear as options throughout the app.

| Tab | What it controls |
|---|---|
| **Spool Weights** | Empty spool tare weights per brand — used for the scale-reading calculator |
| **Brands** | Filament brands shown in autocomplete/dropdowns |
| **Materials** | Material types (PLA, PETG, ABS, etc.) |
| **Subtypes** | Filament subtypes (Matte, Silk, CF, etc.) |
| **Locations** | Purchase locations (Amazon, Aliexpress, etc.) |
| **Storage** | Physical storage location labels |
| **Filament Data** | [[Filament Catalog]] management |

All lists support add and delete. Deleting a list entry does not affect spools or prints that reference it — the value is kept on those records.

The **add row** at the top of each list sticks in place while scrolling, so you can add new entries without scrolling back to the top even on long lists. The Filament Catalog title and action buttons (Export / Import / Add) also stay visible at the top while browsing a large catalog.

### Brand Spool Weights

When you add a spool and enter a **scale reading** (total weight of filament + spool on a scale), the app uses the brand's tare weight to subtract the empty spool weight and calculate remaining filament.

Set or edit these under **Data → Spool Weights**. Default entries are included for Bambu Lab (250g), SUNLU (225g), and Jayo (127g).

---

## Export / Import

![Settings – Export / Import](https://raw.githubusercontent.com/cgradl/filament-manager/master/filament_manager/docs/settings3.png)

Four sub-tabs for data transfer. See the full [[Export and Import]] page for details.

| Tab | Function |
|---|---|
| **Filament Manager** | Full JSON backup and restore of all data |
| **Spools** | CSV export and import of spool inventory |
| **Bambu Cloud** | Import recent print history from Bambu Cloud |
| **Experimental** | Spoolman-compatible JSON export and import from Spoolman |

---

## Appearance

![Settings – Appearance](https://raw.githubusercontent.com/cgradl/filament-manager/master/filament_manager/docs/settings5.png)

### Display

- **Actions at end** — moves edit/delete/history icons to the end of each list row instead of the beginning (useful on wider screens)

### Regional Settings

Override the timezone, currency, and country that the app inherits from Home Assistant. Useful if HA values are incorrect or if running standalone without HA.

| Field | Example |
|---|---|
| Timezone | `Europe/Berlin` |
| Currency | `EUR` |
| Country | `DE` |

Each field shows the current active value and its source (from HA or overridden). Click **Save** to apply.

The configured currency is used everywhere money is shown — dashboard totals and charts, spool prices, print costs, project summaries, and the energy price preview — with the symbol placed according to your language (e.g. `19,99 €` in German, `$19.99` in English).

### Low Stock Alert Threshold

Set the percentage below which spools are flagged as low stock. This threshold affects:
- The **Low Stock Alerts** card on the Dashboard
- The `sensor.filament_manager_low_stock_spools` HA sensor

Default: **20%**. Valid range: 1–100.
