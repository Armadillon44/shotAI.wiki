# FAQ

**Do I need an Anthropic API key to use shotAI?**
No. Capturing, editing, redaction, and every export work with **no key**. A key is only needed
for the optional Generate SOP feature ([[Generating SOPs with Claude]]), and even there you may
not need one: if your organization set shotAI up for work-account sign-in, **Settings → AI**
offers **Sign in with Microsoft** and access comes from your organization instead of a key (see
[[Signing In]]). Without that, a key is bring-your-own (billed to you).

**My company uses Microsoft 365, can I skip the API key?**
Only if your IT department has set shotAI up for it. Open **Settings → AI** and make sure
**AI SOP generation** is on, because the credential controls only appear while it is. If
there's a **Microsoft sign-in** section, click **Sign in with Microsoft** and finish in the
browser; that's all you do in the app, as long as IT has also granted your account shotAI
access (see the next question). If the only credential box is for an **Anthropic API key**,
sign-in isn't set up on this machine, so ask your IT department whether it's available. Signing
in takes priority over a saved key, so you don't have to remove a key you already entered. See
[[Signing In]].

**I signed in, but Claude still won't generate. Now what?**
Signing in proves who you are. Permission to use Claude is a separate grant your IT department
makes to your account. In **Settings → AI**, use **Test connection**: it names which part
failed (**Microsoft sign-in**, **Claude access**, or **Claude API**), because Anthropic refuses
every denied request the same way and shotAI can't tell on its own. **Claude access** means the
sign-in worked but your account hasn't been granted shotAI access yet, so ask your IT
department for it. After they confirm the grant, click **Sign in again** (that's what the
sign-in button reads once you're signed in): a plain retry reuses the sign-in you already had,
which predates the grant, so only a fresh sign-in picks it up. See [[Signing In]] and
[[Troubleshooting]].

**Does shotAI send my screenshots anywhere?**
Only when *you* click **Generate SOP** (and only the redaction-baked screenshots, after a
review + cost estimate you approve). That request goes only to Anthropic. Microsoft sign-in
sends nothing about your screenshots or projects, it only signs you in. No screenshots, project
text, or usage data go anywhere else, and there's no telemetry. Signing in does send two things
that aren't project content: your sign-in itself goes to Microsoft (in your browser, shotAI
never sees your password), and shotAI hands that sign-in to Anthropic in exchange for the
short-lived Claude access it uses on your behalf. See [[Editing and Annotating]] for how
redaction is baked in, and [[Signing In]] for what sign-in stores and sends.

**Does shotAI contact the internet on its own?**
Once a day, when it starts, it asks GitHub whether a newer version of shotAI has been
released, so it can tell you if one has. That's the only request shotAI makes on its own. It
sends nothing about you, your projects, or your usage (it just reads the public Releases page),
and shotAI never downloads or installs an update by itself. Turn it off in **Settings → About →
Check for updates**. Everything else happens because you asked for it: SOP generation goes to
Anthropic when you click **Generate SOP**. If your organization set up work-account sign-in,
three things reach Microsoft, and each of them follows something you did: signing in, using
**Test connection** (which checks your sign-in with Microsoft, then asks Anthropic to confirm
your access), and a generation you asked for renewing a sign-in that has aged out. That
renewed sign-in is traded with Anthropic for the short-lived Claude access the generation uses.
The once-a-day update check is still the only thing shotAI does on its own.

**Is my redaction actually safe?**
Yes: blurs are baked into a flattened copy of the image before anything is exported or sent,
and the export/send path is fail-closed (it refuses a step with an unbaked redaction). Treat
the blur as permanent for sharing, and always eyeball the result.

**What does it cost?**
shotAI is free. Claude SOP generation costs whatever Anthropic charges for the tokens each
run uses; shotAI shows an estimate before sending. Who pays depends on how you're set up: with
your own API key it's billed to you, and under your organization's work-account sign-in the
usage is charged to the organization's Anthropic account rather than to a key of yours, so ask
your IT department how it's accounted for. (The review screen's cost note still reads "billed
to your Anthropic key" either way; that wording hasn't caught up with sign-in.) Lower
**effort** and **screenshot quality** reduce cost.

**Which platforms are supported?**
Windows 10/11 (x64; runs emulated on Windows-on-ARM). macOS is planned but not yet shipped.

**How do I capture the Windows Start menu?**
Open it, then press **Ctrl+Shift+S**. Clicking the Start button to open the menu is a
protected Windows action that isn't delivered to the capture hook. See [[Troubleshooting]].

**Will uninstalling delete my guides?**
No. Projects live in a separate folder (Settings → Storage) that uninstalling doesn't touch.

**Can someone else edit a guide I made?**
Yes: export a **shareable package** (`.zip`); they import it into shotAI and keep editing.
See [[Exporting and Sharing]].

**Can I make the document bigger or smaller?**
Yes: use the **Size** slider in the project's own toolbar (beside the Generate SOP button), not
in Settings. It runs from 65% to 125%, starts at 100%, and is remembered per project. It sets
how wide the guide and its screenshots are on screen and in the **HTML** and **HTML (for
Word)** exports. **PDF** and **Word** are laid out for a fixed page, so there the slider can
make a screenshot smaller but not bigger, and the document column never changes. PowerPoint
slides are a fixed size, so there it can only shrink a screenshot, and the Markdown export
always copies full-resolution images.

**Can I change where projects are stored?**
Yes: **Settings → Storage → Projects folder → Change…**.

**Is there dark mode?**
Yes: **Settings → Appearance → Theme** (System / Light / Dark).

**Can I change the colours, or use our corporate look?**
Yes, from 1.3.0. **View → Brand** switches the accent colours, corner radius and typeface,
in the app and in everything it exports. With a project open, picking a brand **pins that
project** to it, so it keeps exporting that way whatever the app is set to — useful when
one guide belongs to a different audience than the rest. Pick **App default** to unpin.
Exports always use the brand's light palette, because a dark-background SOP is unreadable
printed. See [[Settings]].

**Claude finished but nothing changed except the title. What happened?**
Occasionally a generation comes back with no usable step instructions. Before 1.3.0 that was
applied anyway, so you got a new title and overview with every step caption untouched and no
error — easy to miss until you read the steps. From 1.3.0 shotAI refuses it, tells you, and
leaves the project exactly as it was. Try again, and if it keeps happening raise **Effort**
in Settings → AI. See [[Generating SOPs with Claude]].

**Why is the app "unsigned"?**
It isn't code-signed yet, so SmartScreen warns once on install (**More info → Run anyway**).
Signing is on the roadmap.
