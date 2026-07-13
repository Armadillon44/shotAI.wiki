# Generating SOPs with Claude

shotAI can hand your captured screenshots and captions to **Claude** (Anthropic) and get back
a polished Standard Operating Procedure — an overview plus per-step headings, instructions,
and callouts — applied **in place** to your steps.

This feature is **optional** and **bring-your-own-key**. Capture, editing, redaction, and
export all work with no key at all.

## 1. Add your Anthropic API key

1. Open **Settings → AI**.
2. Turn on **AI SOP generation**.
3. Paste your key into the **Anthropic API key** field and click **Save**.

Where do keys come from?

- Your **organization may provide** a key — paste the one you're given.
- Otherwise create your own at
  [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys). Usage is
  billed to that key.

The key is stored **encrypted** on your machine via the OS credential store (Electron
`safeStorage`). Alternatively, set the `ANTHROPIC_API_KEY` environment variable instead of
saving it in-app. Use **Test connection** to verify it works.

## 2. Tune the output (optional)

In **Settings → AI**:

- **Model** — Claude **Sonnet 5** (the current default).
- **Tone** — **Professional** (default), **Friendly**, **Concise**, or **Detailed**.
- **Effort** — **Low**, **Medium** (default), or **High**. Higher = more thorough, slower,
  and pricier.
- **Custom instructions** (optional) — house style, systems to reference, terms to avoid, etc.

## 3. Generate

In an open project, click **✨ Generate SOP with Claude**.

1. shotAI flattens your steps (baking in redactions) and shows a **review screen**: exactly
   which screenshots will be sent, and an **estimated cost** for this one generation.
2. Click **Send to Claude** to proceed, or **Cancel**.
3. Claude writes the overview and per-step text; shotAI applies it to your steps in place.

If you've generated before, the button reads **✨ Regenerate SOP**.

## 4. Revert if needed

Not happy with the result? Click **↩ Revert AI edits** to restore the project exactly as it
was before generation. shotAI keeps a pre-generation snapshot, so revert is always available
until you regenerate.

A small line under the buttons shows the provenance — e.g. *"Generated with claude-sonnet-5 ·
\<date\>"*.

## What is (and isn't) sent

- **Sent:** the **redaction-baked** screenshots you're generating from, plus their
  captions and window/element metadata — only when you click **Send to Claude**.
- **Not sent:** raw (un-baked) screenshots, anything you redacted, and any step the
  fail-closed gate can't confirm is baked. Nothing else on your machine is transmitted.
- The request goes **only to Anthropic** (`api.anthropic.com`) and is billed to your key.

## Costs

You pay Anthropic directly for the tokens each generation uses. shotAI shows an **estimate
before sending** so there are no surprises. Lower **effort** and lower **screenshot quality**
(Settings → Capture) reduce cost.

---

**Next:** [[Exporting and Sharing]].
