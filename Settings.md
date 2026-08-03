# Settings

Open Settings from the **⚙ Settings** button on the home screen, or the menu bar
(**File → Settings**). Settings are grouped into tabs: **AI · Capture · Appearance · Storage
· About**. **Every change is saved immediately** — there's no separate Save button (except for
the API key, which has its own Save).

---

## AI

Controls Claude SOP generation. See [[Generating SOPs with Claude]] for the full workflow.

- **AI SOP generation** *(toggle)* — master on/off. When **off**, no Claude features appear
  anywhere and nothing ever leaves your machine. When on, the controls below appear.
- **Anthropic API key** — a write-only password field with **Save**, **Clear**, and **Test
  connection**. A status line tells you whether a key is saved, is coming from the
  `ANTHROPIC_API_KEY` environment variable, or isn't set. The key is stored **encrypted** via
  the OS credential store (Electron `safeStorage`); it's never shown back to you. There's a
  link to create a key at the Anthropic console.
- **Model** — the Claude model used. Default **Sonnet 5**.
- **Tone** — **Professional** (default) · **Friendly** · **Concise** · **Detailed**. Each has
  a one-line description of the writing style.
- **Effort** — **Low** · **Medium** (default) · **High**. Higher effort = more thorough
  output, but slower and pricier.
- **Custom instructions** *(optional)* — free text passed to Claude (house style, systems to
  reference, jargon to avoid, required permissions to note, etc.). Character-limited.

---

## Capture

Controls how screenshots are taken while recording. See [[Capturing Steps]].

- **Screenshot quality** *(slider)* — how much captures are downscaled. Lower = smaller files
  and cheaper AI but softer text; higher = sharper and larger. A readability floor keeps small
  captures legible to Claude. Shown as a percentage. **Applies to new captures only** — existing
  screenshots keep the quality they were captured at.
- **Keep shotAI visible during capture** *(toggle, default off)* — demo / screen-share mode.
  Normally shotAI hides its window while recording so it never appears in the screenshots. Turn
  this on to keep the window visible when presenting shotAI live. (With it on, shotAI *will*
  appear in the shots it takes — turn it off for clean SOPs.) shotAI still ignores clicks on
  its own windows either way.

---

## Appearance

- **Theme** — **System** (default) · **Light** · **Dark**.
  - **System** follows your Windows light/dark setting and updates live when the OS switches.
  - **Light** / **Dark** force that theme regardless of the OS.

---

## Storage

- **Projects folder** — where shotAI stores every project (screenshots, manifest, exports).
  Shown as a path with a **Change…** button. Default: `…\Documents\shotAI Projects\`. Existing
  projects created under a previous folder remain reachable.
- **Auto-archive old projects** — automatically archive projects you haven't opened or edited
  within the chosen window: **Never** · **After 1 month** · **After 3 months** (default) ·
  **After 6 months** · **After 1 year**. Archiving compresses a project in place to save disk
  while keeping it listed; opening it restores it automatically. Manual archive/restore always
  works regardless of this setting. See [[Managing Projects]].

---

## About

- **Your name** *(text)* + **Include my name in reports & exports** *(toggle, default off)* —
  set a display name to credit yourself on exports. When the toggle is on, exported documents
  read **"Created on \<date\> by \<your name\>"** instead of just **"Created on \<date\>"**. You
  must enter a name for the toggle to be usable. See [[Exporting and Sharing]].
- **About** — app name, version, platform/architecture, and Electron version (useful when
  reporting an issue).
- **Updates → Check for updates** *(toggle, default on)* — once a day, when shotAI starts, it
  asks GitHub whether a newer version has been released and tells you if one has. It never
  installs anything by itself, and it says nothing when you're up to date.

  This is **the only time shotAI contacts the internet on its own** (everything else is
  local, or a Claude request you asked for). The check sends nothing about you or your
  projects. Turn it off here if you'd rather it didn't, or if your IT department manages
  shotAI's version for you. See [[Installation]].
- **Updates → Check now** *(button)* — checks immediately, ignoring the once-a-day limit, and
  reports either way — including "You're up to date."
- **Getting started → Show intro tour** — replays the first-run coach-mark tour on the home
  screen.

---

## Where settings are stored

App settings live in a JSON file in your Windows user profile (Electron's `userData`
directory). The **API key** is stored separately and **encrypted** via the OS credential
store — not in the settings JSON. Deleting the app doesn't touch your **projects** folder.

---

**Related:** [[Generating SOPs with Claude]] · [[Capturing Steps]] · [[Managing Projects]] ·
[[Troubleshooting]]
