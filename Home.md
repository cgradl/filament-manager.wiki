# Filament Manager

A Home Assistant add-on for tracking 3D printer filament inventory, monitoring print history, and calculating material costs. Integrates natively with **Bambu Lab printers** via Bambu Lab Cloud (MQTT).

---

## Documentation

| Page | Description |
|---|---|
| [[Installation]] | How to install the add-on in Home Assistant |
| [[Configuration]] | Initial setup: Bambu Cloud, printers, AMS trays |
| [[Dashboard]] | Overview stats, charts, alerts, and running jobs |
| [[Spools]] | Managing your filament inventory |
| [[Print History]] | Viewing, logging, and confirming print jobs |
| [[Projects]] | Grouping prints into projects |
| [[Settings]] | All settings explained |
| [[HA Sensors]] | Home Assistant sensor entities pushed by the add-on |
| [[Export and Import]] | Backup, restore, and data transfer |
| [[Filament Catalog]] | Managing the master filament product list |
| [[Bambu Cloud Integration]] | How the Bambu MQTT integration works |
| [[Troubleshooting]] | Common problems and fixes |

---

## Features at a Glance

- **Automatic print detection** — monitors your Bambu Lab printer via Bambu Cloud MQTT; creates print records automatically when a print starts
- **AMS filament tracking** — snapshots filament levels at print start/end; calculates grams used per spool per tray
- **Suggested filament usage** — on print completion the app pre-fills grams used per tray for review
- **Live print status** — active print jobs show real-time stage, progress, remaining time, and active tray
- **Spool inventory** — full CRUD with brand, material, subtype, color, article number, weight, cost, purchase/storage location
- **Filament catalog** — master list of filament products; CSV import/export; auto-fills spool form on selection
- **Print Projects** — group prints into named projects with aggregated stats
- **Cost analytics** — per-print cost, price per kg, inventory value, spend by purchase location
- **HA sensor entities** — three sensors pushed to Home Assistant automatically
- **EN / DE / ES interface** — full translations; inherits language from your HA instance
- **Data export / import** — full JSON backup, spool CSV, Bambu Cloud import, Spoolman export

---

## Requirements

- Home Assistant with Supervisor (Home Assistant OS / HassOS)
- A Bambu Lab account (email + password) for cloud connection

---

## Version

Current release: **0.26.3**
