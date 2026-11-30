# Print History

The Print History page shows all logged print jobs — both automatically detected prints from your Bambu printer and manually entered records.

![Print History](https://raw.githubusercontent.com/cgradl/filament-manager/master/filament_manager/docs/prints.png)

---

## Automatic Print Detection

When a Bambu Lab printer is connected via [[Bambu Cloud Integration|Bambu Cloud Integration]], print jobs are created and closed automatically:

- **Print starts** → a new record is created with the print name, start time, printer, nozzle diameter, and an AMS snapshot
- **Print finishes** → the record is closed; filament used per tray is fetched from the Bambu Cloud task API and stored as **suggested usages** for your review
- **Print fails** → the record is closed and marked as failed

### Suggested Filament Usage

After a print completes, a **yellow scale icon** appears on the print row. This means the app has suggested grams per tray based on Bambu Cloud data, and is waiting for your confirmation.

Click the scale icon to open the **Log Filament Usage** dialog:
- Each AMS tray used in the print is listed with the spool that was loaded at the time — the external spool holder shows up as **External spool** if the print used it
- Gram values are pre-filled from the cloud data — verify and adjust if needed
- Click **Save Usage** to confirm — spool weights are updated immediately

**Multi-spool prints:** when a print used more than one tray (e.g. two different materials, or the AMS auto-switched to a backup spool of the same material), the dialog shows a row for each tray involved. Rows derived from Bambu Cloud data are marked exact; rows where the app estimated the split from the total weight are marked *estimated* so you know to double-check the values before saving.

**Unmatched trays:** if a tray shows *"Spool not matched"* in yellow, the app could not identify which spool was in that slot (for example, you loaded a new spool into the AMS just before the print and hadn't yet assigned it in Filament Manager). You can assign the spool in **Settings → Printers** without closing this dialog, then click the small **Reload** button next to the warning to re-fetch the current slot assignments — the row will update to show the newly assigned spool.

Once usage is confirmed, the yellow icon disappears and the print shows total grams and cost.

> **Tip:** If auto-deduct is enabled on the printer, confirmation is skipped and usages are applied automatically. See [[Configuration#auto-deduct]].

---

## Logging Prints Manually

Click **Log Print** to add a print record without a Bambu printer. Useful for:
- Printers not connected to the app
- Retroactively logging past prints
- Adding notes to a print

### Form Fields

| Field | Description |
|---|---|
| **Print Name** | Name for this print (required) |
| **Description** | Optional short description shown below the name in the list |
| **Model URL** | Link to the model source (MakerWorld, Printables, etc.) — shown as a clickable icon |
| **Started At** | Print start date and time |
| **Finished At** | Print end date and time (read-only when editing an existing record) |
| **Duration (hours)** | Print duration in hours |
| **Printer** | Printer this job was printed on |
| **Project** | Assign to a [[Projects|project]] (only shown when projects exist) |
| **Print succeeded** | Toggle off for failed prints |
| **Deduct from spool** | Whether confirming filament usage should reduce spool weights |

### Filament Used

Add one row per spool used:
- Select the spool from the dropdown (shows remaining %)
- Enter grams used
- Enter the AMS slot (optional, e.g. `ams1_tray2`, or `ext1` for the external spool)

Click **Load from AMS** to pre-fill rows from the current AMS tray assignments of the selected printer (including a spool assigned to the external holder).

---

## Print Row

Each print in the list shows:

- **Success / failure icon** (green check or red X)
- **Print name** with auto badge for cloud-detected prints
- **Project badge** (if assigned to a project)
- **External link icon** (if a model URL is set) — click to open the URL in a new tab
- **Description** (if set) — shown in small text below the name
- **Date, printer, duration** on the second line
- **Model file name** (if different from print name)
- **Total grams and cost** on the right
- **Energy** — kWh consumed and energy cost (€) shown below the filament cost, when available
- **Action buttons**: edit, delete, and log usage (yellow, when pending)

Click anywhere on the row (except action buttons) to expand it and see the full filament usage breakdown per spool.

---

## Searching and Filtering

### Text Search

The search box in the top-right filters prints by name, printer name, material, and color. Results update as you type (300ms debounce).

### Date Filters

The date filter bar stays visible at the top of the page while you scroll through print history, so you can always change the time range without scrolling back up.

Use the date filter bar to narrow results by time period:

| Filter | Options |
|---|---|
| **Month** | This month, last month, or pick a specific month |
| **Week** | This week, last week, or pick a week (snaps to Monday) |
| **Day** | Today, yesterday, or pick a specific date |

Multiple filters combine (date range + text search). Click the **×** button to clear the date filter.

---

## Load More

Print history loads 50 records at a time. Click **Load more** at the bottom to fetch the next page. The count shows how many records remain.

---

## Editing a Print

Click the **pencil icon** to edit a print. You can change the name, description, URL, project assignment, and notes freely. Editing the filament usage section requires clicking **Edit Usages** first — this will recalculate spool weights when saved.

---

## Deleting a Print

Click the **trash icon** and confirm. Deleting a print that had confirmed filament usage automatically restores the consumed grams back to the affected spools (logged as `Print deleted` in each spool's weight history).
