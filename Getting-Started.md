# Getting Started

This walkthrough takes you from a fresh install to a finished, exported guide. It takes
about five minutes.

## The home screen

When you open shotAI you land on the **home screen**. At the top is a capture area:

- A **name** field for your new guide.
- A **Capture ▸** button (starts recording).
- An **Empty Project** button (creates a project with no steps — build it from images/text).
- A **capture mode** picker: **Screen · Window · Area · Auto**.

Below that is your **project list** (empty on first run), with **Projects** and **Archive**
tabs.

## 1. Record a process

1. Type a **name** for the guide (e.g. *"Reset the label printer"*).
2. Pick a **capture mode** — start with **Screen** if you're not sure. (See
   [[Capturing Steps]] for what each mode does.)
3. Click **Capture ▸**.

shotAI hides its own window and shows a small always-on-top **toolbar** at the top of the
screen. Now just **do the task** — click through it normally in whatever app you're
documenting.

- **Every click becomes a step**: shotAI captures the screen, the window you're in, the name
  of the button/field you clicked, and a marker where you clicked. You'll see a brief green
  flash on each capture.
- Need to capture something the mouse can't trigger normally (like the Windows **Start
  menu**)? Press **Ctrl+Shift+S** to capture the current screen on demand.

When you're done, click **Stop** on the toolbar. (Use **Pause** to stop capturing
temporarily, or the red **✕** to discard the recording.)

## 2. Review and clean up the steps

shotAI opens the project in the **report view** — your steps as a scrollable list, each with
its screenshot, a click marker, a caption, and room for instructions.

You can:

- **Reorder, retitle, or delete** steps.
- **Add** a text note, a **callout** (note / caution / warning), or another image between steps.
- Open a screenshot in the **image editor** to draw **arrows, boxes, and text**, adjust the
  **crop**, or **redact** (blur) anything sensitive.

See [[Editing and Annotating]] for the full editor.

> **Redaction is safe by design:** anything you blur is baked into the image before it's ever
> exported or sent to Claude — the original pixels never leave your machine.

## 3. (Optional) Let Claude write the SOP

If you've added your Anthropic API key (see [[Generating SOPs with Claude]]), click
**✨ Generate SOP with Claude**. shotAI shows you exactly which screenshots will be sent and
an estimated cost first. Claude then writes an overview and per-step instructions **in
place**. Don't like it? **↩ Revert AI edits** puts everything back.

No key? No problem — you can write the instructions yourself and still export.

## 4. Export or share

Click **⬇ Export** and choose a format:

- **HTML** — one self-contained file, best for sharing.
- **Word** (`.docx`) / **PowerPoint** (`.pptx`) — edit in Office.
- **PDF**, **Markdown**, or **HTML (for Word)**.
- A **shareable package** — a `.zip` another shotAI user can import and keep editing.

See [[Exporting and Sharing]].

## 5. Find it later

Back on the home screen, your project appears in the list with a **Draft** or **SOP ready**
chip. You can sort, group by date, select several at once for bulk actions, or **archive**
old projects to save space. See [[Managing Projects]].

---

**Next:** dive into [[Capturing Steps]], or set up [[Generating SOPs with Claude]].
