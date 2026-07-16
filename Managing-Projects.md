# Managing Projects

The home screen is your project workspace. This page covers finding, organizing, and
bulk-managing your guides.

## The project list

Each project appears as a card showing its **title**, a **status chip**, and metadata (**step
count · last-modified date**), with an **Open** button and a **⋯** overflow menu.

The list **auto-refreshes** so it stays accurate when projects change outside the app — e.g.
cloud sync, or edits made on another machine. It re-lists when the window regains focus and
periodically (~20s) while the home screen is showing; refreshes pause while you're typing in
search or renaming so the list never shifts under you.

### Status chips

- **SOP ready** (green) — Claude has written the guide (it has an overview or AI-written steps).
- **Draft** (amber) — captured but no SOP generated yet.

### Per-project actions (⋯ menu)

- **Rename**
- **Reveal in Explorer** — open the project folder.
- **Archive** / **Restore** — see below.
- **Export →** — export this project to any format.
- **Delete** — removes the project folder and its screenshots (confirmed first).

## Search

The **search box** in the list header filters projects as you type. It matches both the
project **title** and the **text inside** the project — step captions, instructions, and the
SOP overview — so you can find a guide by something written in one of its steps, not just its
name. **Title matches rank first**, then projects that matched only on their content appear
under a **"Matches in content"** divider. Search is scoped to the current tab (Projects or
Archive). Clear it with the **✕** button or by pressing **Esc**.

## Sorting and grouping

- **Sort** by **Name**, **Created**, or **Modified**, with an ascending/descending toggle.
- When sorted by a **date** (Created or Modified), the list is **grouped by time span**:
  **This Week · Last Week · This Month · Last Month · Older** (calendar-accurate). Sorting by
  **Name** shows a flat list.

## Tabs: Projects vs Archive

Two tabs at the top of the list:

- **Projects** — your active guides.
- **Archive** — projects that have been archived (see below). Each tab shows a count.

## Multi-select and bulk actions

Tick the checkbox on any card to enter selection mode. A **bulk-action bar** appears with:

- **Select all** / **Clear** (or press **Esc** to clear).
- **Archive** (or **Restore**, in the Archive tab).
- **Export** — pick one format; each selected project exports to its own folder.
- **Delete** — removes all selected projects (confirmed first).

**Shift-click** a second checkbox to select a **range**.

## Archiving (save space without losing projects)

Archiving **compresses a project in place** — its screenshots and exports are packed into a
single `archive.zip` inside the project folder and the loose copies removed, so it takes far
less disk. The project **stays listed** (under the **Archive** tab) with its title, dates, and
step count intact.

- **Open an archived project** and shotAI **automatically restores it** first, then opens it —
  no manual unzip step.
- Archiving is **safe**: the compressed copy is fully written and verified **before** any
  original file is deleted.
- Archive/restore manually anytime via the **⋯** menu or the bulk bar.

### Auto-archive by age

**Settings → Storage → Auto-archive old projects** archives projects you haven't opened or
edited within a chosen window, automatically:

- **Never** (off) · **After 1 month** · **After 3 months** (default) · **After 6 months** ·
  **After 1 year**.

Auto-archive runs in the background; manual archive/restore always works regardless of the
setting.

## Importing a shared project

Home → **⤓ Import project**, or **File → Import Project… (Ctrl+O)**, to bring in a shared
`.zip` package as a new project. See [[Exporting and Sharing]].

## Where projects live

All projects are stored under the folder shown in **Settings → Storage → Projects folder**
(default: `…\Documents\shotAI Projects\`). You can change this location there. Each project is
a self-contained folder (manifest + screenshots + exports).

---

**Next:** [[Settings]].
