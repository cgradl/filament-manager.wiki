# Installation

## Requirements

- Home Assistant with Supervisor (Home Assistant OS or Supervised)
- A Bambu Lab account (email + password)

---

## Adding the Repository

1. In Home Assistant, go to **Settings → Add-ons → Add-on Store**
2. Click the **three-dot menu** (top right) → **Repositories**
3. Paste the following URL and click **Add**:
   ```
   https://github.com/cgradl/filament-manager
   ```
4. Close the dialog — the **Filament Manager** add-on will appear in the store

---

## Installing the Add-on

1. Click **Filament Manager** in the add-on store
2. Click **Install** and wait for the build to complete (first install downloads and builds the container — this takes a few minutes)
3. Once installed, go to the **Configuration** tab — no options need to be changed
4. Click **Start**
5. Enable **Start on boot** and optionally **Watchdog** for automatic restarts
6. Click **Open Web UI** or navigate via the sidebar panel

---

## First Run

On first start the app:
- Creates the SQLite database at `/data/filament.db` (persists across updates)
- Runs any pending schema migrations automatically
- Seeds default filament materials, subtypes, brands, and brand spool weights

No manual database setup is required.

---

## Updating

Updates are applied through the standard HA add-on update mechanism:

1. **Settings → Add-ons → Filament Manager** — a badge appears when an update is available
2. Click **Update**
3. The database is preserved; schema migrations run automatically on startup

---

## Next Steps

→ [[Configuration]] — connect to Bambu Lab Cloud and add your printer
