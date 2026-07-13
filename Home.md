# shotAI Wiki

**shotAI** is a local-first SOP (Standard Operating Procedure) builder for Windows. You
record a process on screen; shotAI captures a screenshot and the clicked UI element for
each step, then turns them into an editable, annotated step-by-step guide. Optionally,
**Claude** rewrites the captured steps into a polished SOP — overview, per-step
instructions, and cautions.

Everything is stored and processed **on your machine**. The only time anything leaves your
computer is when you ask Claude to write the SOP — and that request goes only to Anthropic.

---

## New here? Start with these

1. **[[Installation]]** — download and install shotAI (2 minutes).
2. **[[Getting Started]]** — record and export your first guide, start to finish.

## Using shotAI

- **[[Capturing Steps]]** — capture modes, what gets recorded, the manual-capture hotkey, and tips for tricky surfaces.
- **[[Editing and Annotating]]** — insert steps (text, image, +Capture, +Screenshot), callouts, arrows, boxes, text, cropping, and **redacting** sensitive info.
- **[[Generating SOPs with Claude]]** — connect your API key and have Claude write the guide.
- **[[Exporting and Sharing]]** — HTML, Word, PowerPoint, PDF, Markdown, and shareable packages.
- **[[Managing Projects]]** — the home screen: **search**, sort, group, multi-select, and archive.

## Reference

- **[[Settings]]** — every setting and option, tab by tab.
- **[[Troubleshooting]]** — SmartScreen, the Windows Start menu, the API key, and more.
- **[[FAQ]]**

---

## How it works, in one picture

```
 Record  ──►  Review & annotate  ──►  Generate SOP (optional)  ──►  Export / Share
 click through   edit steps, draw       Claude writes the guide      HTML · Word · PPT
 your process    arrows, redact         from your screenshots        PDF · Markdown · pkg
```

Each click you make while recording becomes a **step**: a screenshot, the window you were
in, the name of the thing you clicked, and a marker showing where. You then clean up the
steps, optionally let Claude write the instructions, and export.

## At a glance

| | |
|---|---|
| **Platform** | Windows 10/11 (x64; runs emulated on Windows-on-ARM) |
| **Cost** | Free. Claude SOP generation uses **your own** Anthropic API key (billed per use). Everything else works with no key. |
| **Privacy** | Local-first. No telemetry. Screenshots never leave your machine except in an SOP-generation request you approve. |
| **Latest release** | See the [Releases page](https://github.com/Armadillon44/shotAI/releases). |
