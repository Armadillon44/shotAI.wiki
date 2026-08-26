# shotAI Wiki

**shotAI** is a local-first SOP (Standard Operating Procedure) builder for Windows. You
record a process on screen; shotAI captures a screenshot and the clicked UI element for
each step, then turns them into an editable, annotated step-by-step guide. Optionally,
**Claude** rewrites the captured steps into a polished SOP: overview, per-step
instructions, and cautions.

Everything is stored and processed **on your machine**. Your screenshots leave your computer
only when you ask Claude to write the SOP, and that request goes only to Anthropic. If your
organization set shotAI up for work-account sign-in, shotAI also contacts Microsoft when you
click **Sign in with Microsoft**, when you click **Test connection**, and to renew your
sign-in during a generation you asked for. Signing in also sends that sign-in to Anthropic,
which trades it for short-lived Claude access. None of it happens on shotAI's own initiative.
See [[Signing In]].

---

## New here? Start with these

1. **[[Installation]]**: download and install shotAI (2 minutes).
2. **[[Getting Started]]**: record and export your first guide, start to finish.

## Using shotAI

- **[[Capturing Steps]]**: capture modes, what gets recorded, the manual-capture hotkey, and tips for tricky surfaces.
- **[[Editing and Annotating]]**: insert steps (text, image, +Capture, +Screenshot), callouts, arrows, boxes, text, cropping, and **redacting** sensitive info.
- **[[Signing In]]**: sign in with your work account, where your organization set that up, so Claude works without an API key.
- **[[Generating SOPs with Claude]]**: sign in or connect your API key, then have Claude write the guide.
- **[[Exporting and Sharing]]**: HTML, Word, PowerPoint, PDF, Markdown, and shareable packages.
- **[[Managing Projects]]**: the home screen, with **search**, sort, group, multi-select, and archive.

## Reference

- **[[Settings]]**: every setting and option, tab by tab.
- **[[Troubleshooting]]**: SmartScreen, the Windows Start menu, signing in, the API key, and more.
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

Each project also has its own **Size** slider in the bar above the report (65% to 125%,
100% to start). It makes the document column and its screenshots narrower or wider on
screen and in the **HTML** exports; text stays the same size at every setting. The
fixed-page formats follow it only part way: in a **PDF** the screenshots resize but the
text always spans the page, in **Word** the screenshots shrink but grow hardly at all (the
largest settings all come out the same), and in **PowerPoint** a smaller setting shrinks
the slide screenshots while a larger one changes nothing.

## At a glance

| | |
|---|---|
| **Platform** | Windows 10/11 (x64; runs emulated on Windows-on-ARM) |
| **Cost** | Free. Claude SOP generation uses your **work account** once you sign in (where your organization set that up), otherwise **your own** Anthropic API key (billed per use). Everything else works with no key. |
| **Privacy** | Local-first. No telemetry. Screenshots never leave your machine except in an SOP-generation request you approve. The once-a-day update check is the only thing shotAI does on its own. |
| **Latest release** | See the [Releases page](https://github.com/Armadillon44/shotAI/releases). |
