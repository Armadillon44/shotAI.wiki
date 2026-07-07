# Editing and Annotating

After capturing, each project opens in the **report view** — your steps as a scrollable
list. This page covers editing the steps themselves and the per-screenshot image editor,
including **redaction**.

## The report view

Each step shows its screenshot with a **click marker**, a **caption/heading**, and space for
an **instruction** and a **note**. From here you can:

- **Reorder** steps and **edit** their text inline (heading, instruction, note).
- **Delete** a step (floating control over the image) and **zoom** a step's image in the report.
- **Add content between steps** using the hover **+** affordance: a **text** step, a
  **callout** (note / caution / warning), or an **image**.
- **Edit the overview** — the SOP's lead-in paragraph. You can write your own or edit the one
  Claude generates (see [[Generating SOPs with Claude]]).
- **Open a screenshot in the image editor** (below) to annotate, crop, or redact.

### Callouts

A **callout** is a highlighted box for something that isn't a numbered step — a **note**,
**caution**, or **warning**. Callouts render un-numbered (they're annotations, not steps) and
carry through to every export. You can convert a plain text step to/from a callout.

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
