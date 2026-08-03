# Troubleshooting

Common issues and how to resolve them.

## "Windows protected your PC" when installing

shotAI isn't code-signed yet, so SmartScreen warns on first run of the installer. Click
**More info → Run anyway**. The publisher is **LFI**. See [[Installation]].

## The Windows Start menu won't capture when I click it

Clicking the **Start button to open** the Start menu is a protected Windows shell action —
Windows does **not** deliver that click to shotAI's low-level capture hook, so no step is
created. (Clicks that *close* the menu, and clicks elsewhere, capture fine.)

**Workaround:** open the Start menu, then press **Ctrl+Shift+S** to capture the current
screen. This reliably captures the Start menu (and any other transient surface). This is a
Windows limitation, not something shotAI can work around in code.

## Some clicks didn't become steps

- Make sure you weren't **paused** (check the toolbar).
- **Clicks on shotAI's own windows** (the toolbar/pill) are ignored on purpose.
- Very **rapid double-clicks** are intentionally collapsed into a single step.
- For anything the hook can't see (menus, hovers), use **Ctrl+Shift+S**.
- **Check whether the toolbar reported an error.** If a capture fails during recording, the
  toolbar's top bar turns red and shows the message in place of its hint (hover it for the
  full text). It clears once the next capture succeeds, so it may have come and gone — the
  log has the full history either way (see *Where are my projects / logs?* below).

## The app looks like software rendering / graphics glitches

Hardware acceleration is **on by default**. shotAI only disables the GPU automatically when it
detects x64 running under **Windows-on-ARM emulation**. To override, set an environment
variable before launching:

- `SHOTAI_ENABLE_GPU=1` — force GPU **on**.
- `SHOTAI_ENABLE_GPU=0` — force GPU **off** (use if you see rendering artifacts on a
  problematic GPU/driver).

## My API key won't save

- **"Secure storage is unavailable"** — your system can't provide the OS credential store
  shotAI uses to encrypt the key. Set the `ANTHROPIC_API_KEY` environment variable instead.
- **A previously saved key can't be read** — clear it and re-enter (this can happen if the
  Windows profile that encrypted it changed). Use **Clear**, then paste and **Save** again.
- Use **Test connection** to confirm the key reaches Anthropic.

## "Generate SOP" is disabled

Check, in order:

- **Settings → AI → AI SOP generation** is **on**.
- A valid **API key** is saved (status line confirms it) — **Test connection** to be sure.
- The project has at least **one screenshot** step.
- You're not mid-edit on a text step (finish the edit first).

## Export failed / refused a step

- shotAI **refuses to export a step whose redaction or crop hasn't been baked** (a
  safety feature). Re-open that step in the editor and **Save** to bake it, then export again.
- **PDF export produced nothing** on a headless/software-rendered setup — try **HTML** or
  **Markdown** instead.
- **Exporting HTML takes a few seconds.** Each screenshot is compressed individually. The
  Export button counts them (**"Exporting HTML… 4/10"**) — it isn't stuck.

## Images won't paste into a knowledge-base article

Use the **HTML** export (not "HTML (for Word)"), open it in a browser, select all, copy, and
paste. shotAI keeps the pasted payload small on purpose so the editor can accept it — see
[[Exporting and Sharing]].

If images still come out broken or only the last one survives:

- **Paste into a draft, then save and reload** before publishing — that's the only way to see
  what the editor actually kept.
- **Split a very long SOP** into two articles. These editors re-upload every pasted image and
  have their own ceiling on how much they'll take at once.
- **Don't paste from the "HTML (for Word)" file** into a KB editor — that variant is tuned for
  Word and Google Docs and keeps larger images.

## Screenshots look too small to read in an exported document

That's the capture, not the export. A full-desktop screenshot has to shrink a lot to fit the
document column. **Crop the step** in the editor, or capture just the **window** or a dragged
**area** next time, and re-export.

## The "Installed apps" icon looks generic

Fixed in current builds — the Add/Remove-Programs icon is corrected at install time. If an
**older** install still shows the generic icon, installing a newer version fixes it. See
[[Installation]] → Updating.

## Where are my projects / logs?

- **Projects:** the folder in **Settings → Storage** (default `…\Documents\shotAI Projects\`).
- **App + settings:** `%LocalAppData%\shotai\` and Electron's `userData` directory.

---

Still stuck? Open an issue on the
[repository](https://github.com/Armadillon44/shotAI) with your **About** info
(Settings → About) and what you were doing.
