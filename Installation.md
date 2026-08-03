# Installation

shotAI ships as a standard Windows installer. You don't need administrator rights, and it
installs just for your user account.

## 1. Download

1. Go to the [**Releases** page](https://github.com/Armadillon44/shotAI/releases).
2. Under the latest release, download the installer asset named:

   ```
   shotAI-<version>-Setup.exe
   ```

   (for example, `shotAI-1.1.6-Setup.exe`).

## 2. Run the installer

Double-click the downloaded `...-Setup.exe`. It installs silently for the current user and
launches shotAI automatically when finished. A shortcut is added to the Start menu.

### "Windows protected your PC" (SmartScreen)

shotAI is **not yet code-signed**, so Windows SmartScreen may show a blue
*"Windows protected your PC"* dialog the first time you run the installer. This is expected
for an unsigned app — it is not a virus warning.

To proceed:

1. Click **More info**.
2. Click **Run anyway**.

The publisher shows as **LFI**. You only see this once per installer.

## 3. Where things go

| What | Location |
|---|---|
| **The app** | `%LocalAppData%\shotai\` (e.g. `C:\Users\<you>\AppData\Local\shotai\`) |
| **Your projects** | `…\Documents\shotAI Projects\` by default — **configurable** in Settings → Storage |
| **Your API key** (if set) | Encrypted in your Windows user profile via the OS credential store |

Your **projects are stored separately from the app**, so updating or uninstalling shotAI
never deletes your work.

## Updating

**shotAI tells you when a newer version is available.** Once a day, when it starts, it
checks the Releases page. If there's something newer you'll see a notice on the home
screen with a link to the download — and nothing at all if you're already up to date.

To update, download the newer `shotAI-<version>-Setup.exe` and run it. It updates the
existing installation in place, and your projects and settings are preserved.

You can also check whenever you like: **Settings → About → Updates → Check now**. That one
tells you either way, including when you're current.

> shotAI **never downloads or installs an update by itself** — it only tells you one
> exists. Real auto-update isn't built yet
> ([#54](https://github.com/Armadillon44/shotAI/issues/54)).

> The check is the only time shotAI contacts the internet on its own, and it sends nothing
> about you or your projects. Turn it off any time in **Settings → About**.

## Uninstalling

Open **Settings → Apps → Installed apps**, find **shotAI**, and choose **Uninstall**. This
removes the app only; your projects folder is left untouched. To remove your projects too,
delete the projects folder shown in shotAI's **Settings → Storage**.

---

## Silent / unattended install (for IT deployment)

shotAI's installer is a **Squirrel** `Setup.exe`. A normal double-click is already
low-friction — it installs for the current user with just a brief progress animation (no
Next/Next/Finish wizard) and then launches the app. For scripted or managed rollouts, run it
with the `--silent` switch:

```
shotAI-<version>-Setup.exe --silent
```

`--silent` suppresses the progress animation and does **not** launch the app after installing.

**Notes for IT:**

- **Per-user install.** shotAI installs into the signed-in user's profile
  (`%LocalAppData%\shotai\`) and needs no administrator rights. Deploy it in the **user
  context** — a system/device-context deployment (for example, Intune in *device* context) has
  no user profile to install into.
- **Squirrel-style switch.** Use `--silent`, not `/S`, `/quiet`, or `/qn` — those belong to
  NSIS/MSI installers, and shotAI isn't one.
- **Uninstall** is per-user, via **Settings → Apps → Installed apps** or the Squirrel
  uninstaller under `%LocalAppData%\shotai\`.
- **Not code-signed yet.** `--silent` hides shotAI's own UI, but it does **not** bypass Windows
  SmartScreen/Defender (see [SmartScreen](#windows-protected-your-pc-smartscreen) above). In a
  managed environment you may need to allow or trust the app until code-signing is in place.

---

## Building from source (developers)

shotAI is an Electron + React app. To run it from source:

**Prerequisites**
- **Node.js** LTS (developed on Node 24) and **npm** 11
- **Windows 10/11** (x64, or Windows-on-ARM — it builds/ships x64 and runs emulated)
- Git

**Steps**

```sh
git clone https://github.com/Armadillon44/shotAI.git
cd shotAI
npm install      # restores the x64 native binaries
npm start        # launch the app (Forge + Vite dev servers)
```

**Build an installer**

```sh
npm run make     # → out/make/squirrel.windows/x64/shotAI-<version>-Setup.exe
```

Other useful scripts: `npm test` (unit tests), `npm run lint`, and
`npm run build:element-locator` (rebuilds the native UI-element addon; needs Rust via
rustup). See the repository README for architecture and the x64-on-ARM notes.

---

**Next:** [[Getting Started]] — record your first guide.
