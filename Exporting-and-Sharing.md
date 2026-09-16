# Exporting and Sharing

shotAI exports your finished guide to several formats, and can produce a shareable package
another shotAI user can import and keep editing.

## Exporting a single project

Open the project and click **⬇ Export** in the report bar, then pick a format:

| Format | File | Best for |
|---|---|---|
| **HTML** | `.html` | One self-contained file (images embedded) — easiest to share/open anywhere, and the one to use for **pasting into a knowledge-base article** (see below). |
| **Word** | `.docx` | Editing in Microsoft Word. |
| **PowerPoint** | `.pptx` | Training decks — one slide per step. |
| **PDF** | `.pdf` | Print-ready, fixed layout. |
| **Markdown** | `.md` in a **self-contained folder** (the `.md` + its `images/`) | Wikis, repos, docs-as-code. |
| **HTML (for Word)** | `.html` | A simple, Arial-styled page — paste into Word or Google Docs. Screenshots are sized to paste at a readable width rather than full resolution. |

When you export, a **Save dialog** opens, defaulting to the project's own **`export/`** folder
— save it there or pick any other location (Cancel aborts). shotAI reveals the file when it's
done. Markdown always saves as a **self-contained folder** (`<name>/` holding the `.md` and its
`images/`) so your chosen location stays tidy.

Every step renders as a distinct **card** — a numbered (or callout-glyph) badge beside its
framed content — consistently across all formats. **Section dividers** carry through as an
un-numbered heading with a rule above it (a phase break), never a colored box. A **narrow
capture** (a small window or dragged area) is **centered** in the same column width as
full-width steps in HTML, PDF, and Word, so the column doesn't read as ragged.

### Pasting into a knowledge-base article

To get an SOP into a **Freshservice** (or similar) knowledge-base article, export **HTML**,
open the file in your browser, select all, copy, and paste into the article.

Two things make this work, and both are automatic:

- **Step cards keep the document's column width** instead of stretching to the editor's full
  width. KB editors strip the page's outer wrapper on paste, so each block carries its own
  width.
- **Screenshots are embedded as AVIF**, a modern image format that is dramatically smaller.
  A 13-step SOP goes from roughly 48 MB of embedded image data down to about 170 KB. That
  matters because these editors re-upload every pasted image and fail — often silently, or
  with only the last image surviving — when handed too much at once.

Because each screenshot is encoded individually, exporting HTML takes a few seconds for a
long SOP. The Export button counts the images as it goes (**"Exporting HTML… 4/10"**) so you
can tell it's working rather than stuck.

> **Tip:** paste into a **draft** first, then **save and reload** the article to confirm the
> images stuck before publishing.

> If a screenshot's on-screen text looks too small to read in the article, that's the capture,
> not the export — a full-desktop shot shrinks a lot to fit the column. Crop the step (or
> capture just the window) and re-export.

### Brand

Every format carries the project's **brand** — its accent colours, corner radius and
typeface — so a document looks the same wherever it was exported from and by whom. Set it
with **View → Brand**; with a project open, that pins the project to it. See
[[Settings]] for how pinning works.

Two details worth knowing:

- **The PDF embeds the typeface.** It is the one export that reaches a reader who has never
  installed the font, so the glyphs travel inside the file. The other formats name the
  typeface instead and fall back gracefully if it isn't installed — embedding it in the HTML
  export would consume most of a knowledge-base editor's paste budget and the images would
  silently drop instead.
- **Exports always use the brand's light palette**, whatever the app is set to. A
  dark-background SOP is unreadable printed and ruinous on toner, and an export is not a
  screenshot of the app.

### The document footer

Every exported document is footed with **"Created on \<date\>"**. If you set your name in
**Settings → About** and enable **"Include my name in reports & exports"**, it reads
**"Created on \<date\> by \<your name\>"** instead.

### Redaction & exports

Exports always use the **redaction-baked** copy of each screenshot. If a step has an unbaked
redaction/crop, shotAI refuses to export it rather than risk leaking the original — re-open
that step and **Save** to bake it. See [[Editing and Annotating]].

## Bulk export (several projects at once)

On the home screen you can select multiple projects and export them together — see
[[Managing Projects]]. Click **⤓ Export ▾** and pick a format under one of two destinations:

- **Each project's own folder** — every selected project exports into its own `export/` folder.
- **One shared folder…** — pick a single folder once, and all the exports land there.

A progress indicator counts **"Exporting N of M…"** as it works; with the shared-folder option
the folder opens once when the whole run finishes.

## Shareable packages (round-trip)

A **package** is a `.zip` that bundles a whole project so **someone else with shotAI can
import it and keep editing** — unlike the document exports above, which are final output.

### Export a package

Use the package export option and choose how screenshots are included:

- **Redacted only (default, safest):** each screenshot is collapsed to its
  redaction-baked render, and annotations/crops are cleared. Originals **never leave your
  machine**; redactions are permanent in the shared copy.
- **Include originals (opt-in):** ships the original screenshots plus baked renders so the
  recipient can fully re-edit — which means **redactions are recoverable**. Only use this with
  people you trust with the raw captures. shotAI warns you before choosing this.

### Import a package

Two ways:

- Home screen → **⤓ Import project**.
- Menu bar → **File → Import Project…** (**Ctrl+O**).

The imported package becomes a **new project** (with a fresh identity, so it never collides
with the sender's). shotAI validates the package as untrusted input on the way in.

---

**Next:** [[Managing Projects]].
