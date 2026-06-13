# Projects

Projects let you group related print jobs together — for example all parts that belong to a single build, or all prints for a specific client or purpose. The project view aggregates totals across all assigned prints so you can see the full picture at a glance.

![Projects](https://raw.githubusercontent.com/cgradl/filament-manager/master/filament_manager/docs/projects.png)

---

## Creating a Project

1. Go to **Projects** in the sidebar
2. Click **New Project**
3. Enter a **name** (required) and an optional **description**
4. Click **Save**

---

## Project Card

Each project is shown as a card with:

- **Print count** — number of prints assigned (test prints shown with a flask icon if any exist)
- **Total filament** — combined grams across all prints (shown in kg)
- **Total cost** — combined filament + energy cost across all prints
- **Total energy** — combined kWh consumed across all prints (shown when energy tracking is configured)
- **Energy cost** — combined electricity cost across all prints (shown when a price sensor is configured)
- **Total duration** — combined print time in hours
- **Filament breakdown** — color-coded list showing each material used, its color, and grams consumed across all prints in the project; sorted by grams (highest first)
- **Nozzle diameters** — unique nozzle sizes used

Click anywhere on the card header to expand it and see the individual print jobs assigned to it. Each print row shows the material cost, energy consumption + cost, and total cost. A flask button on each row lets you toggle the test print flag (see below).

---

## Test Prints

A print can be flagged as a **test print** within a project. This is useful for distinguishing calibration or prototype prints from production prints when reviewing project costs.

To toggle the flag, expand a project card and click the **flask icon** (🧪) on any print row. An amber flask means the print is marked as a test print; a grey flask means it is not.

The test-print flag is stored per project — the same print can be a test in one project and a regular print in another (though assigning the same print to multiple projects is uncommon).

When a project contains at least one test print, a **summary row** at the bottom of the expanded print list shows totals split into **Production** and **Test** — print count, filament used (kg), material + energy cost, and energy consumed (kWh, when energy tracking is configured). This makes it easy to see at a glance what was actually spent on finished parts versus calibration runs.

---

## Assigning Prints to a Project

### From the Projects Page

1. Click the **layers icon** on any project card
2. A checklist appears showing all unassigned prints plus any prints already in this project
3. Check the prints you want to include, uncheck any you want to remove
4. Click **Save**

Stats on the card update immediately after saving.

### From the Print Form

When editing or creating a print, a **Project** dropdown appears at the bottom of the form (only shown when at least one project exists). Select the project to assign the print, or leave it blank to unassign.

---

## Removing Prints from a Project

- **Via the project's assign dialog** — uncheck the print and save
- **Via the print form** — set the Project field to "— none —" and save

The print record is preserved; it just loses its project link.

---

## Editing a Project

Click the **pencil icon** on the project card to rename it or update the description.

---

## Deleting a Project

Click the **trash icon** and confirm. The project is deleted but all assigned prints are retained — they simply become unassigned.

---

## Export / Import

Projects are included in the full JSON backup/restore. See [[Export and Import]].
