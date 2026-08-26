# Troubleshooting

Common issues and how to resolve them.

## "Windows protected your PC" when installing

shotAI isn't code-signed yet, so SmartScreen warns on first run of the installer. Click
**More info → Run anyway**. The publisher is **LFI**. See [[Installation]].

## The Windows Start menu won't capture when I click it

Clicking the **Start button to open** the Start menu is a protected Windows shell action:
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
  full text, or click **Dismiss**). It clears once the next capture succeeds, so it may have
  come and gone; the log has the full history either way (see *Where are my projects / logs?*
  below).

## The app looks like software rendering / graphics glitches

Hardware acceleration is **on by default**. shotAI only disables the GPU automatically when it
detects x64 running under **Windows-on-ARM emulation**. Overriding that takes an environment
variable set before shotAI launches, so ask your IT department to set one of these for you:

- `SHOTAI_ENABLE_GPU=1` forces GPU **on**.
- `SHOTAI_ENABLE_GPU=0` forces GPU **off** (use if you see rendering artifacts on a
  problematic GPU/driver).

## Sign-in fails, or the browser tab never comes back

**Sign in with Microsoft** opens your default browser and shotAI waits for it (the button
reads **Waiting for your browser…**). The browser hands the finished sign-in back to shotAI on
this machine, so:

- **Finish it in the tab that opened.** On success the page reads *Signed in to shotAI. You can
  close this tab and return to the app.* Close the tab and go back to shotAI: **Settings → AI →
  Microsoft sign-in** should now show **Signed in as** your account.
- **If the page says the sign-in failed,** close the tab and click **Sign in with Microsoft**
  again.
- **If nothing ever comes back,** close the tab and try once more. If it keeps hanging, or the
  browser never opens the page at all, ask your IT department: something on the machine or
  network may be blocking the hand-back.
- **Signed in as the wrong account?** Click **Sign out**, then sign in again. Signing out
  clears the account shotAI saved, but not the Microsoft session in your browser: if the
  browser signs you straight back in as the same account, sign out of that account in the
  browser too and try again, then ask your IT department if it keeps happening. Signing out
  does not delete a saved API key.

See [[Signing In]] for the whole sign-in walkthrough.

## I'm signed in but Claude access is refused

Signing in proves who you are. Permission to use Claude is granted separately, by your IT
department, to your account.

Anthropic refuses every denied request in exactly the same way, so shotAI cannot tell you *why*
it was refused. That's what **Test connection** is for (in **Settings → AI → Microsoft
sign-in**, where it appears once you're signed in): it names the part that failed.

- **"Microsoft sign-in: …"** means shotAI couldn't get a current sign-in for your account, so
  the saved one has expired or couldn't be read. Click **Sign in again** (the sign-in button is
  renamed once you're signed in) and finish in the browser.
- **"Claude access: …"** means your sign-in worked, but your account hasn't been granted shotAI
  access (or the grant was removed). This is the usual one. Ask your IT department for shotAI
  access. A **request access** link appears under any failed test on a machine set up for
  sign-in. Where your IT department supplied a link, it opens your organization's own request
  page. Where they didn't, it opens shotAI's public issue page on GitHub, which is not the
  place for an internal access request: if you land on a GitHub page, close it and ask your IT
  department instead.
- **"Claude API: …"** means sign-in and access both worked and the request to Claude itself
  failed, for example the model you picked isn't available to your sign-in, or that sign-in
  isn't permitted to use it. Try another model in **Settings → AI**, and if it keeps failing,
  send the message to your IT department.

**After IT grants access, click Sign in again.** Retrying reuses the sign-in you already have,
which was issued before the grant and doesn't carry it, so it keeps failing and looks like
nothing was granted. Only a fresh sign-in picks the grant up. See [[Signing In]].

## Settings asks for an API key when I expected Microsoft sign-in

If **Settings → AI** shows only the **Anthropic API key** box and no **Microsoft sign-in**
section, work-account sign-in isn't set up on this machine, or the setup hasn't reached it yet.

- **Check that AI SOP generation is on** (top of the AI tab). While it's off you see neither
  the sign-in section nor the key box, only a line saying Claude SOP generation is off.
- **Close Settings and open it again**, then look. shotAI re-reads the configuration your
  organization delivers each time the AI tab loads, so a correction shows up without a
  restart. (Restarting shotAI also works.)
- Still no **Microsoft sign-in** section: ask your IT department whether work-account sign-in
  is available for shotAI on your machine. It's something they deliver, not a setting you can
  turn on in the app.
- A saved API key keeps working in the meantime. See [[Signing In]] for what each mode looks
  like.

## Generation says to add an API key even though I signed in

Open **Settings → AI** and check that the **Microsoft sign-in** section says **Signed in as**
your account.

- **If it doesn't**, click **Sign in with Microsoft** and finish in the browser. shotAI uses
  your sign-in ahead of any saved key, so once the panel shows you signed in, the message goes
  away.
- **If it does**, read the message again. On a machine set up for sign-in, shotAI asks you to
  *sign in*, never for a key: the wording is **Sign in with your Microsoft account to use
  Claude**, and the project toolbar says **Sign in with Microsoft in ⚙ Settings**. A message
  that names an **API key** means shotAI isn't seeing your organization's sign-in setup at
  that moment, and the **Microsoft sign-in** section will be missing from **Settings → AI**
  too. Close shotAI, reopen it, and try once more; if it comes back, send your IT department
  the exact wording. See *Settings asks for an API key when I expected Microsoft sign-in*
  above.

## My API key won't save

- **"Secure storage is unavailable"**: your system can't provide the OS credential store
  shotAI uses to encrypt the key, so a key can't be saved here. Ask your IT department to set
  the `ANTHROPIC_API_KEY` environment variable for you instead.
- **A previously saved key can't be read**: clear it and re-enter (this can happen if the
  Windows profile that encrypted it changed). Use **Clear**, then paste and **Save** again.
- Use **Test connection**, under the key box, to confirm the key reaches Anthropic. Where
  work-account sign-in is set up, the key box (and that button) sit behind **Use my own
  Anthropic API key instead**.

## "Generate SOP" is disabled

Check, in order:

- **Settings → AI → AI SOP generation** is **on**.
- A credential is in place: either **Signed in as** your account under **Microsoft sign-in**,
  or an **API key** saved (the status line under the key box confirms it). Either one is
  enough. Where sign-in is set up, the key box is hidden until you expand **Use my own
  Anthropic API key instead**.
- The project has at least **one screenshot** step. Text steps on their own aren't enough.
- A generation isn't already running (while one is, the button reads **Preparing…**).

## Export failed / refused a step

- **The Export button is greyed out while you're editing a text step.** Finish that edit
  (its tooltip says so), and check the project has at least one screenshot.
- shotAI **refuses to export a step whose redaction or crop hasn't been baked** (a
  safety feature). Re-open that step in the editor and **Save** to bake it, then export again.
- **PDF export produced nothing** on a headless/software-rendered setup: try **HTML** or
  **Markdown** instead.
- **Exporting HTML takes a few seconds.** Each screenshot is compressed individually. The
  Export button counts them (**"Exporting HTML… 4/10"**), so it isn't stuck.

## Images won't paste into a knowledge-base article

Use the **HTML** export (not "HTML (for Word)"), open it in a browser, select all, copy, and
paste. shotAI keeps the pasted payload small on purpose so the editor can accept it (see
[[Exporting and Sharing]]).

If images still come out broken or only the last one survives:

- **Paste into a draft, then save and reload** before publishing. That's the only way to see
  what the editor actually kept.
- **Split a very long SOP** into two articles. These editors re-upload every pasted image and
  have their own ceiling on how much they'll take at once.
- **Turn the Size slider down** in the project toolbar (say to 80%). Smaller screenshots mean
  a smaller paste for the editor to swallow.
- **Don't paste from the "HTML (for Word)" file** into a KB editor. That variant is tuned for
  Word and Google Docs and keeps larger images.

## Screenshots look too small to read in an exported document

That's the capture, not the export. A full-desktop screenshot has to shrink a lot to fit the
document column. **Crop the step** in the editor, or capture just the **window** or a dragged
**area** next time, and re-export.

You can also widen the whole document: the **Size** slider in the project toolbar goes from
65% to 125% (100% by default). The **HTML** and **HTML (for Word)** exports follow it, so at
125% the document column and the screenshots in it come out larger. **PDF** and **Word** are
laid out for a fixed page, so there the slider can make a screenshot smaller but not bigger,
and the document column never changes. A PowerPoint slide is a fixed size, so there the slider
can only make a screenshot smaller, and the Markdown export always copies full-resolution
images.

## The "Installed apps" icon looks generic

Fixed in current builds: the Add/Remove-Programs icon is corrected at install time. If an
**older** install still shows the generic icon, installing a newer version fixes it. See
[[Installation]] → Updating.

## Where are my projects / logs?

- **Projects:** the folder in **Settings → Storage** (default `…\Documents\shotAI Projects\`).
- **App + settings:** `%LocalAppData%\shotai\` and Electron's `userData` directory.

---

Still stuck? Open an issue on the
[repository](https://github.com/Armadillon44/shotAI) with your **About** info
(Settings → About) and what you were doing.
