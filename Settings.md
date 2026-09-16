# Settings

Open Settings from the **⚙ Settings** button on the home screen, or the menu bar
(**File → Settings**). Settings are grouped into tabs: **AI · Capture · Appearance · Storage
· About**. **Every change is saved immediately**: there's no separate Save button (except for
the API key, which has its own Save).

---

## AI

Controls Claude SOP generation. See [[Generating SOPs with Claude]] for the full workflow.

**Which controls appear here depends on your organization.** If your organization has set shotAI
up for Microsoft sign-in, the **Microsoft sign-in** group appears and the API key moves behind a
disclosure. If it hasn't, sign-in isn't mentioned anywhere and the **Anthropic API key** field is
shown outright.

- **AI SOP generation** *(toggle)*: master on/off. When **off**, no Claude features appear
  anywhere and nothing ever leaves your machine. When on, the controls below appear, including
  whichever credential controls apply to your machine.
- **Microsoft sign-in** *(only when your organization has set it up, and only while AI SOP
  generation is on)*: use your work account instead of an API key. Signed out, the group tells
  you to sign in with your work account to use AI features, and that no API key is needed
  because access is granted by your organization. Signed in it reads *"shotAI uses your work
  account for AI features. No API key needed. Configured by your organization."* followed by
  **Signed in as** and your account. Signed out there is one button, **Sign in with Microsoft**
  (it reads **Waiting for your browser…** while your browser is open). Once you're signed in
  that button reads **Sign in again**, and **Sign out** and **Test connection** appear beside
  it. A **Connected** or **Error** chip shows the result of the last test. While you're signed
  in, shotAI uses your work account and doesn't consult a saved API key at all. See
  [[Signing In]].
- **Use my own Anthropic API key instead** *(only when sign-in is set up)*: a collapsed
  disclosure, closed by default. Opening it reveals the API key group below, so a key of your
  own is always within reach on a machine set up for sign-in. Opening it doesn't switch you off
  your work account, though: while you're signed in the work account wins and a saved key is
  ignored. Click **Sign out** and the saved key takes over.
- **Anthropic API key**: a write-only password field with **Save**, **Clear**, and **Test
  connection**. A status line tells you whether a key is saved, is coming from the
  `ANTHROPIC_API_KEY` environment variable, or isn't set. The key is stored **encrypted** via
  the OS credential store (Electron `safeStorage`); it's never shown back to you. There's a
  link to create a key at the Anthropic console. This is the whole story when your organization
  hasn't set up sign-in.
- **Test connection**: runs a real check rather than just validating what you typed, and names
  the stage that failed. In the **Microsoft sign-in** group it only appears once you're signed
  in. Under sign-in there are three stages, and a failure is labeled **Microsoft sign-in:**,
  **Claude access:**, or **Claude API:**, which is how you tell "not signed in" from "Claude
  access hasn't been granted to my account yet" from a problem with the Claude request itself.
  Quote that label if you contact IT. Any failed sign-in test is followed by a **request
  access** link (every machine set up for sign-in has one), under a line that always opens
  *"Your sign-in worked"*, even when sign-in is the stage that failed. Go by the stage label,
  not by that line. Where your IT department supplied the address, the link opens your
  organization's own request page. Otherwise it opens shotAI's public issues page on GitHub,
  which is not the place for an internal access request, so ask your IT department instead.
  Either way, once access is granted click **Sign in again**: a retry on its own re-uses the
  sign-in shotAI already holds and keeps failing.
- **Model**: the Claude model used. Default **Sonnet 5**.
- **Tone**: **Professional** (default) · **Friendly** · **Concise** · **Detailed**. Each has
  a one-line description of the writing style.
- **Effort**: **Low** · **Medium** (default) · **High**. Higher effort = more thorough
  output, but slower and pricier.
- **Custom instructions** *(optional)*: free text passed to Claude (house style, systems to
  reference, jargon to avoid, required permissions to note, etc.). Character-limited.

---

## Capture

Controls how screenshots are taken while recording. See [[Capturing Steps]].

- **Screenshot quality** *(slider)*: how much captures are downscaled. Lower = smaller files
  and cheaper AI but softer text; higher = sharper and larger. A readability floor keeps small
  captures legible to Claude. Shown as a percentage. **Applies to new captures only**: existing
  screenshots keep the quality they were captured at.
- **Show shotAI in remote sessions & screen shares** *(toggle, default off)*: by default shotAI
  is hidden from all screen capture, which is what keeps it out of its own screenshots, but it
  also makes shotAI invisible in Teams, Splashtop, GoToAssist and similar. Turn this on to see
  and use the app over a remote connection. Your screenshots stay clean: shotAI still hides
  itself while recording, and the capture pill is excluded from each shot as it's taken. shotAI
  still ignores clicks on its own windows either way.

---

## Appearance

- **Theme**: **System** (default) · **Light** · **Dark**.
  - **System** follows your Windows light/dark setting and updates live when the OS switches.
  - **Light** / **Dark** force that theme regardless of the OS.

> **Looking for the brand?** It isn't in Settings — it lives in the menu bar under
> **View → Brand**, because it is not only an app preference. Light/dark is about your
> screen; the brand is about the **documents you produce**, so a project can be pinned to
> one. See "Brand" below.

### Brand

**View → Brand** chooses which brand shotAI wears: the accent colours, the corner radius,
and the typeface, in the app itself and in everything it exports.

It works on two levels, and the difference matters:

- **With no project open**, you are setting the **app** brand. New projects and the home
  screen follow it.
- **With a project open**, picking a brand **pins that project** to it. The project then
  renders and exports in that brand no matter what the app is set to, so a document looks
  the same whoever opens it and wherever they export it from. Pick **App default** to
  unpin it again.

The pin is stored in the project itself, so it travels with a shareable package and is
understood by the macOS app too. A project pinned to a brand a build doesn't recognise
(because it was pinned by a newer version) falls back to that machine's app brand rather
than losing the pin — reopen it on an up-to-date build and it is still there.

The home screen and Settings always use the app brand, since they don't belong to any one
project.

> **Looking for document size?** It isn't a global setting. Each project carries its own,
> set with the **Size** slider in the project's own toolbar: **65%** to **125%**, default
> **100%**, in 5% steps. It changes how wide the document and the screenshots in it are
> (text stays the same size), both in the in-app report and in what you export. HTML follows
> it exactly. A PDF always spans the printed page, so there the setting changes the
> screenshots rather than the document. Word's page is fixed too, so a smaller setting
> shrinks its screenshots but a larger one barely changes them. PowerPoint slides are a
> fixed size, so there a smaller setting shrinks the screenshots and a larger one changes
> nothing, and Markdown has no page width of its own to follow. See
> [[Exporting and Sharing]].

---

## Storage

- **Projects folder**: where shotAI stores every project (screenshots, manifest, exports).
  Shown as a path with a **Change…** button. Default: `C:\Users\<you>\shotAI Projects\`, which
  is your own user folder, not Documents. Existing projects created under a previous folder
  remain reachable.
- **Auto-archive old projects**: automatically archive projects you haven't opened or edited
  within the chosen window: **Never** · **After 1 month** · **After 3 months** (default) ·
  **After 6 months** · **After 1 year**. Archiving compresses a project in place to save disk
  while keeping it listed; opening it restores it automatically. Manual archive/restore always
  works regardless of this setting. See [[Managing Projects]].

---

## About

- **Your name** *(text)* + **Include my name in reports & exports** *(toggle, default off)*:
  set a display name to credit yourself on exports. When the toggle is on, exported documents
  read **"Created on \<date\> by \<your name\>"** instead of just **"Created on \<date\>"**. You
  must enter a name for the toggle to be usable. See [[Exporting and Sharing]].
- **About**: app name, version, platform/architecture, and Electron version (useful when
  reporting an issue).
- **Updates → Check for updates** *(toggle, default on)*: once a day, when shotAI starts, it
  asks GitHub whether a newer version has been released and tells you if one has. It never
  installs anything by itself, and it says nothing when you're up to date.

  This is **the only time shotAI contacts the internet on its own**. Everything else is either
  local or something you started: a Claude request you sent, a **Test connection** you ran, or
  a Microsoft sign-in you clicked. shotAI never signs you in or renews a sign-in in the
  background. The check sends nothing about you or your projects. Turn it off here if you'd
  rather it didn't, or if your IT department manages shotAI's version for you. See
  [[Installation]].
- **Updates → Check now** *(button)*: checks immediately, ignoring the once-a-day limit, and
  reports either way, including "You're up to date."
- **Getting started → Show intro tour**: replays the first-run coach-mark tour on the home
  screen.

---

## Where settings are stored

App settings live in a JSON file in your Windows user profile (Electron's `userData`
directory). The **API key** is stored separately and **encrypted** via the OS credential
store, not in the settings JSON. Your **Microsoft sign-in** is kept the same way: encrypted by
the OS, separate from the settings file, never in plain text. If it can't be read back on this
machine (for example if your Windows profile was moved or restored onto another machine),
shotAI simply asks you to sign in again. Your project's **Size** setting lives with the
project, in its own file, not in Settings. Deleting the app doesn't touch your **projects**
folder.

---

**Related:** [[Generating SOPs with Claude]] · [[Capturing Steps]] · [[Managing Projects]] ·
[[Troubleshooting]]
