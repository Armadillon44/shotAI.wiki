# Capturing Steps

Capturing is how shotAI turns a task you perform into a sequence of documented steps.

## What gets captured on each click

While recording, **every left-click** you make (in any app) creates a **step** containing:

- A **screenshot** at the moment of the click.
- The **active window** (app + title), used for context and captions.
- The **name of the UI element** you clicked — e.g. *"Save"* button — read via Windows UI
  Automation, so captions are meaningful without OCR.
- The **click location**, drawn as a marker ring on the screenshot.

Right-click context menus are handled specially: the menu **selection** is captured as its
own step so the open menu is visible. Rapid **double-clicks** are collapsed into a single
step.

## Capture modes

Pick a mode before you start recording:

| Mode | What it captures |
|---|---|
| **Screen** | The whole monitor the click happened on. Simplest and most reliable — start here. |
| **Window** | A specific window you pick, cropped to that window (includes its title bar and any dropdowns that paint within it). |
| **Area** | A fixed rectangle you drag out once; every step is cropped to that region. |
| **Auto** | shotAI decides per click — an app window, an OS-shell region (taskbar/tray/Start), or the full desktop. |

For **Window** mode you'll pick the target window from a dropdown; for **Screen** with
multiple monitors you can pick which monitor.

## The recording toolbar

When recording starts, shotAI **hides its own window** (so it never appears in your
screenshots) and shows a small always-on-top **toolbar** that reads
*"Click anything to capture a step · Ctrl+Shift+S"*. It has:

- **Pause** — temporarily stop capturing (click again to resume).
- **Stop** — finish and open the project.
- **✕ (discard)** — throw the recording away.

Each successful capture flashes a brief green ring so you know it registered.

### If a capture fails

If something goes wrong mid-recording, the toolbar turns its top bar **red** and replaces the
hint line with the error, next to a **Dismiss** button. Because shotAI's main window is hidden
while you record, the toolbar is the only place this can appear — so a long recording can't
fail silently without you noticing.

Hover the message to read it in full if it's too long for the toolbar. It clears itself as
soon as your **next capture succeeds**, and it never carries over into a new recording.

> shotAI ignores clicks on its **own** windows (the toolbar and any shotAI UI), so operating
> the toolbar never creates junk steps.

## Manual capture: Ctrl+Shift+S

Press **Ctrl+Shift+S** at any time during recording to capture the **current screen on
demand**, without clicking. Use this for anything the normal click-capture can't see:

- The **Windows Start menu** (see the note below).
- Hover states, tooltips, or transient UI.
- A "final result" screen you want to include.

## Resuming a recording

Open an existing project and click **⏺ Resume capturing** in the report bar to add more
steps to it — they append to the end.

## Capture quality

**Settings → Capture → Screenshot quality** controls how much captures are downscaled.
Lower = smaller files and cheaper AI, with softer text; higher = sharper and larger. A
built-in readability floor keeps small captures legible. The setting applies to **new**
captures only. See [[Settings]].

## Showing shotAI to other people

The app window hides itself while recording, so it never lands in your screenshots.

If you need someone else to **see** shotAI, over a remote-control session or a screen
share, turn on **Settings → Capture → "Show shotAI in remote sessions & screen shares"**.
The window and the capture bar then appear to tools like Teams, Splashtop and GoToAssist,
while still being left out of the screenshots shotAI takes. Your guides stay clean.

Recording still hides the main window either way, so a remote viewer follows along using
the capture bar. See [[Settings]].

---

## Tips & gotchas

- **The Windows Start menu won't capture on click.** Clicking the Start button to *open* the
  menu is a protected Windows action that isn't delivered to shotAI's capture hook, so it
  produces no step. **Workaround:** open the Start menu, then press **Ctrl+Shift+S** to
  capture it. (This is a Windows limitation, not a shotAI bug — details in
  [[Troubleshooting]].)
- **Nothing is captured while paused** — watch the toolbar state.
- **Clicks on shotAI's own windows are ignored** on purpose.

---

**Next:** [[Editing and Annotating]] — polish the captured steps.
