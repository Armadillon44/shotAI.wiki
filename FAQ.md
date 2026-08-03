# FAQ

**Do I need an Anthropic API key to use shotAI?**
No. Capturing, editing, redaction, and every export work with **no key**. A key is only needed
for the optional Generate SOP feature ([[Generating SOPs with Claude]]), and it's
bring-your-own (billed to you).

**Does shotAI send my screenshots anywhere?**
Only when *you* click **Generate SOP** (and only the redaction-baked screenshots, after a
review + cost estimate you approve). That request goes only to Anthropic. Nothing else is
uploaded; there's no telemetry. See [[Editing and Annotating]] for how redaction is baked in.

**Does shotAI contact the internet on its own?**
Once a day, when it starts, it asks GitHub whether a newer version of shotAI has been
released, so it can tell you if one has. That's it. The request sends nothing about you, your
projects, or your usage — it just reads the public Releases page — and shotAI never downloads
or installs an update by itself. Turn it off in **Settings → About → Check for updates**. The
only other outbound request is the SOP generation you explicitly ask for.

**Is my redaction actually safe?**
Yes — blurs are baked into a flattened copy of the image before anything is exported or sent,
and the export/send path is fail-closed (it refuses a step with an unbaked redaction). Treat
the blur as permanent for sharing, and always eyeball the result.

**What does it cost?**
shotAI is free. Claude SOP generation costs whatever Anthropic charges for the tokens each
run uses; shotAI shows an estimate before sending. Lower **effort** and **screenshot quality**
reduce cost.

**Which platforms are supported?**
Windows 10/11 (x64; runs emulated on Windows-on-ARM). macOS is planned but not yet shipped.

**How do I capture the Windows Start menu?**
Open it, then press **Ctrl+Shift+S**. Clicking the Start button to open the menu is a
protected Windows action that isn't delivered to the capture hook. See [[Troubleshooting]].

**Will uninstalling delete my guides?**
No. Projects live in a separate folder (Settings → Storage) that uninstalling doesn't touch.

**Can someone else edit a guide I made?**
Yes — export a **shareable package** (`.zip`); they import it into shotAI and keep editing.
See [[Exporting and Sharing]].

**Can I change where projects are stored?**
Yes — **Settings → Storage → Projects folder → Change…**.

**Is there dark mode?**
Yes — **Settings → Appearance → Theme** (System / Light / Dark).

**Why is the app "unsigned"?**
It isn't code-signed yet, so SmartScreen warns once on install (**More info → Run anyway**).
Signing is on the roadmap.
