# Generating SOPs with Claude

shotAI can hand your captured screenshots and captions to **Claude** (Anthropic) and get back
a polished Standard Operating Procedure (an overview plus per-step headings, instructions, and
callouts) applied **in place** to your steps.

This feature is **optional**. Capture, editing, redaction, and export all work without it.

There are two ways to reach Claude. If your organization has set shotAI up for it, you sign in
with your Microsoft work account and no API key is involved. Otherwise it is
**bring-your-own-key**: you supply an Anthropic API key.

## 1. Get access to Claude

### Sign in with your Microsoft work account

If your organization has set shotAI up for sign-in:

1. Open **Settings → AI**.
2. Turn on **AI SOP generation**.
3. Under **Microsoft sign-in**, click **Sign in with Microsoft** and complete sign-in in your
   browser.

No API key is needed, access is granted by your organization. Settings then shows **Signed in
as** with your account, and a **Test connection** button appears that checks the whole path end
to end. Signing in is not quite the whole story: your IT department also has to grant your
account access to Claude. The detail, including what to do when that access hasn't been granted
yet, is on [[Signing In]].

If sign-in isn't set up on your machine, the **Microsoft sign-in** controls don't appear at all
and the API key below is the way in.

### Use your own Anthropic API key

1. Open **Settings → AI**.
2. Turn on **AI SOP generation**.
3. Paste your key into the **Anthropic API key** field and click **Save**.

Where do keys come from?

- Your **organization may provide** a key, so paste the one you're given.
- Otherwise create your own at
  [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys). Usage is
  billed to that key.

The key is stored **encrypted** on your machine via the OS credential store (Electron
`safeStorage`). Alternatively, set the `ANTHROPIC_API_KEY` environment variable instead of
saving it in-app. Use **Test connection** to verify it works.

Where sign-in is set up, this route is still there, behind **Use my own Anthropic API key
instead**. Being signed in wins: while you're signed in, shotAI uses your work account and
doesn't use a saved key or the environment variable. Sign out and a saved key takes over again.

## 2. Tune the output (optional)

In **Settings → AI**:

- **Model**: Claude **Sonnet 5** (the current default).
- **Tone**: **Professional** (default), **Friendly**, **Concise**, or **Detailed**.
- **Effort**: **Low**, **Medium** (default), or **High**. Higher = more thorough, slower,
  and pricier.
- **Custom instructions** (optional): house style, systems to reference, terms to avoid, etc.

## 3. Generate

In an open project, click **✨ Generate SOP with Claude**.

The button is greyed out only when the project has no screenshots yet, or when shotAI has no
credential at all. Being signed in enables it, and so does having your own key saved, even if
you never sign in. When there's no credential, the link beside the button takes you to the
right place in ⚙ Settings for your machine: sign-in where your organization set that up, the
API key where it didn't.

1. shotAI flattens your steps (baking in redactions), then sends the assembled request to
   Anthropic to be priced. This is the **Preparing and Estimating AI Cost…** step, and it has
   its own **Cancel**. Your screenshots and captions leave your machine here, not later.
2. A **review screen** then shows exactly which screenshots went out, and an **estimated cost**
   for this one generation. Click **Send to Claude** to authorize the generation, or **Cancel**
   to stop before Claude writes anything.
3. Claude writes the overview and per-step text; shotAI applies it to your steps in place.

If you've generated before, the button reads **✨ Regenerate SOP**.

### If a generation comes back empty

Occasionally Claude returns something that reads like a result but contains no step
instructions — either it wrote none, or it wrote them against step numbers that don't match
any of your screenshots. Before 1.3.0 that was applied anyway: you got a new title and
overview, every step caption unchanged, and no error, which is easy to miss until you read
the steps.

From 1.3.0 shotAI refuses it and tells you, and **your project is left exactly as it was** —
same title, same overview, same captions, and no revert point created. The message is:

> Claude returned an incomplete SOP — no step instructions were written. Try again, and
> consider raising Effort (Settings ▸ AI) — low effort sometimes under-produces.

Trying again usually works. If it keeps happening, raise **Effort** in Settings → AI; low
effort is the setting most likely to under-produce on a long project.

## 4. Revert if needed

Not happy with the result? Click **↩ Revert AI edits** to restore the project exactly as it
was before Claude first touched it. The snapshot shotAI keeps is that pristine original, and it
survives regenerating, so revert always takes you back past every AI pass rather than to the
previous one. The button goes away only once you have reverted.

A small line under the buttons shows the provenance, e.g. *"Generated with claude-sonnet-5 ·
\<date\>"*.

## What Claude changes, and what it leaves alone

Generation edits your project in place, but what you wrote yourself stays yours.

- **Your callouts and text steps are left alone.** Claude is told which blocks you wrote, which
  kind each one is (note, caution, warning, section heading, or a plain text step), and where it
  sits in the sequence, so it writes around them instead of over them.
- **Captions you edited are what Claude works from.** If you rewrote a caption after an earlier
  generation, Claude is shown your wording, not the caption it wrote last time. Your wording is
  the starting point, not a protected block: the new generation still replaces that caption with
  Claude's version. The overview below is the one thing whose heading is pinned.
- **An overview you wrote stays yours.** Claude tightens the wording but keeps your heading and
  your facts: the heading comes back exactly as you typed it, and the body may be reworded for
  clarity, grammar, and voice without dropping or replacing anything you stated. If Claude sends
  back no overview at all, yours stays put.
- An overview **Claude** wrote is a different matter. A later generation rewrites that freely.

None of this replaces revert. **↩ Revert AI edits** still restores the project exactly as it was
before Claude's first pass, including which parts you had written yourself.

## What is (and isn't) sent

- **Sent:** the **redaction-baked** screenshots you're generating from, plus their
  captions and window/element metadata, the project **title**, your **overview** heading and
  body when you wrote one, and the heading and body of each text step and callout. This goes out
  during **Preparing and Estimating AI Cost…**, before the review screen; clicking **Send to
  Claude** is what authorizes the generation itself.
- **Not sent:** the un-redacted version of anything you redacted. Redactions are baked into a
  flattened copy, and only that copy is sent. If a redaction or crop hasn't been baked yet, the
  fail-closed gate refuses the whole generation with an error telling you which step to open in
  the editor and save, rather than sending that raw screenshot.
- The generation request goes **only to Anthropic** (`api.anthropic.com`).
- If you're signed in, that request is authorized by your work account, and that does add one
  thing to what Anthropic receives: shotAI sends the sign-in token Microsoft gave it to
  Anthropic and gets back a short-lived Claude credential. That token identifies your work
  account and your organization's shotAI setup, and carries no project content. Neither it nor
  the credential is ever shown to you. Microsoft is contacted when you click **Sign in with
  Microsoft**, when you click **Test connection**, and to renew your sign-in during a
  generation you asked for, never in the background. No screenshots, captions, or project
  content ever go to Microsoft.
- If you're using your own key, the request is authorized by that key, which is sent with it.

## Costs

Every generation uses tokens, and shotAI shows an **estimate before the generation runs** either
way, so there are no surprises. Lower **effort** and lower **screenshot quality** (Settings → Capture)
reduce cost.

- **Signed in with your work account:** the generation runs through your organization's
  Anthropic setup rather than through a key of yours, so no key of yours is involved. Ask your
  IT department how that usage is accounted for. Since 1.3.0 the review screen names the
  right one: signed in, it says the generation is billed to your organization's Anthropic
  account rather than to a key of yours.
- **Your own API key:** you pay Anthropic directly for the tokens each generation uses.

---

**Next:** [[Exporting and Sharing]].
