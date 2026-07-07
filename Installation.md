# Installation

shotAI ships as a standard Windows installer. You don't need administrator rights, and it
installs just for your user account.

## 1. Download

1. Go to the [**Releases** page](https://github.com/Armadillon44/shotAI/releases).
2. Under the latest release, download the installer asset named:

   ```
   shotAI-<version>-Setup.exe
   ```

   (for example, `shotAI-1.0.0-rc5-Setup.exe`).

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

Download the newer `shotAI-<version>-Setup.exe` from the Releases page and run it. It
updates the existing installation in place. Your projects and settings are preserved.

> There is no automatic update yet — check the Releases page for new versions.

## Uninstalling

Open **Settings → Apps → Installed apps**, find **shotAI**, and choose **Uninstall**. This
removes the app only; your projects folder is left untouched. To remove your projects too,
delete the projects folder shown in shotAI's **Settings → Storage**.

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
