# Editing and Annotating

After capturing, each project opens in the **report view** — your steps as a scrollable
list. This page covers editing the steps themselves and the per-screenshot image editor,
including **redaction**.

## The report view

Each step is a distinct **card** — a numbered badge (or a callout glyph) beside the step's
framed content — so steps read as separate units. It shows the screenshot with a **click
marker**, a **caption/heading**, and space for an **instruction**. This framing carries through
to every export. From here you can:

- **Reorder** steps and **edit** their text inline (heading, instruction).
- **Delete** a step (floating control over the image) and **zoom** a step's image in the report.
- **Add content between steps** using the hover **+** affordance:
  - a **text** step or an **image**,
  - a **callout** (note / caution / warning),
  - a **section** divider (see below),
  - **+ Capture** — record more steps starting at that spot: pick a capture mode
    (Screen / Window / Area / Auto), click through the steps as usual, and they're spliced
    into the report in order,
  - **+ Screenshot** — a one-shot grab inserted with **no click**: the whole screen, a chosen
    window, or a dragged area (shotAI hides itself for the grab).

  New numbered steps renumber automatically.
- **Edit the overview** — the SOP's lead-in paragraph. You can write your own or edit the one
  Claude generates (see [[Generating SOPs with Claude]]).
- **Open a screenshot in the image editor** (below) to annotate, crop, or redact.

### Callouts

A **callout** is a highlighted box for something that isn't a numbered step — a **note**,
**caution**, or **warning**. Callouts render un-numbered (they're annotations, not steps) and
carry through to every export. To convert an existing text step, use its **⋯** ("More step
actions") menu: **Make note / caution / warning callout**, **Change to** another type, or
**Convert to plain text**. Because callouts aren't counted, converting renumbers the remaining
steps automatically — in the report and every export.

### Section dividers

A **section** marks where the procedure moves into a new phase. It renders as a **thin rule
above a bold heading** (with optional body text) — **not** a numbered step and **not** a colored
box. Insert one from the **+** menu (**+ Section**), or convert a text step via its **⋯** menu
(**Make section divider**). Sections are un-numbered, so the surrounding steps stay a contiguous
`1..N`, and the divider carries through to every export. When Claude generates an SOP that spans
phases, its phase headings come through as sections rather than extra numbered steps.

## The image editor

Open a step's screenshot to edit it. Tools include:

- **Arrow** — point at what matters.
- **Box** — outline a region.
- **Text** — type directly on the image; set size and color.
- **Callout marker / click marker** — emphasize where to click.
- **Blur (redact)** — hide sensitive regions (see below).
- **Crop** — trim the screenshot to the relevant area.
- **Zoom** — zoom the editing canvas (doesn't change the exported image).

Set **color** and **size** for the active tool in the edit bar. When you **Save/Apply**,
shotAI writes a **flattened** copy of the image with your annotations (and redactions) baked
in; that flattened copy is what the report and every export use.

Reopen a step later and your crop, annotations, and redactions are preserved for further
editing.

## Redaction (hiding sensitive information)

Redaction is a first-class, **safe-by-design** feature.

### How to redact

1. Open the screenshot in the image editor.
2. Choose **Blur / Redact** and draw over each sensitive region (names, emails, tokens,
   account numbers, etc.).
3. **Save** the step.

### Auto-redact

Click **Auto-redact** to run **local OCR** over the screenshot. It reads the text
**offline** (no network, no cloud) and suggests regions that look sensitive so you can redact
them quickly.

### Why it's safe

- Redactions are **baked into the flattened image** the moment you save. The report, every
  export, and any Claude request use that baked copy — **the original pixels never leave your
  machine**.
- The export/send path is **fail-closed**: if a step has a redaction (or crop) that hasn't
  been baked yet, shotAI **refuses** to export or send that step rather than risk emitting the
  raw screenshot.

> Redaction is a visual blur baked into the image. Treat it like a permanent black bar for
> sharing purposes — always confirm the blurred copy looks right before distributing.

---

**Next:** [[Generating SOPs with Claude]] or [[Exporting and Sharing]].
