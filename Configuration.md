# Configuration

## 1. Connect to Bambu Lab Cloud

1. Open the add-on web UI and go to **Settings → Cloud Config**
2. Under **Bambu Lab Cloud**, enter your Bambu account **email** and **password**
3. Click **Connect**

### Two-Factor Authentication (2FA)

If your Bambu account has 2FA enabled:
1. A 6-digit verification code is sent to your registered email address
2. Enter the code in the **Verification Code** field that appears
3. Click **Verify**

Once connected, the status shows **Connected as \<email\>** and your registered printers are listed under **Bambu Lab Devices**.

### Region

Select the correct region for your account before connecting:

| Region | When to use |
|---|---|
| **Global / North America** | Most accounts outside China |
| **Europe** | EU-region accounts |
| **China** | Accounts registered on the Chinese platform |

The region affects which MQTT broker and API endpoints are used. If your printer does not come online after connecting, try a different region.

---

## 2. Add a Printer

1. Go to **Settings → Printers → Add Printer**
2. Enter a **friendly name** for the printer (this is used as a label throughout the app)
3. Select your device from the **Device Serial** dropdown (populated from your Bambu Cloud account)
4. Set the **number of AMS units** connected (1–4)
5. Click **Save**

The printer will connect via MQTT within a few seconds and appear as active.

### Auto-Deduct

The **Auto-deduct filament on print completion** toggle controls whether filament usage is applied automatically when a print finishes, without requiring manual confirmation.

- **Off (default)** — after each print the app shows a confirmation dialog with suggested grams per tray; you review and save manually
- **On** — suggested usages are applied immediately without confirmation

See [[Print History]] for details on the confirmation workflow.

---

## 3. AMS Tray Assignment

To link your physical spools to the AMS slots for accurate tracking:

1. Go to **Settings → Printers** and expand your printer
2. Under **AMS Tray Assignment**, each tray slot is listed with the material and color reported by the printer
3. Click **Assign** next to a tray to pick a spool from your inventory
4. Click **Sync** (or **Sync All**) to refresh the live AMS data from the printer

### Auto-Match

The **Auto-match** button (header) and the sparkle button (per-tray) automatically find the best-matching spool in inventory based on material and color.

Tiebreaker order:
1. Lowest remaining weight first (use up partial spools)
2. Oldest purchase date (FiFo)

---

## 4. Appearance / Regional Settings

Go to **Settings → Appearance → Regional Settings** to override timezone, currency, and country. By default these are inherited from your Home Assistant instance.

These settings are required if running Filament Manager without Home Assistant (standalone mode).

---

## Next Steps

- [[Spools]] — add your filament inventory
- [[Dashboard]] — understand the overview page
