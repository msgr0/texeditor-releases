# TexEditor Releases

Public release downloads for **TexEditor** — a native macOS LaTeX editor (SwiftUI + STTextView + PDFKit + SyncTeX).

- **Latest download:** [Releases ▸ Latest](https://github.com/msgr0/texeditor-releases/releases/latest)
- **Requirements:** macOS 14+ and a TeX distribution ([MacTeX](https://www.tug.org/mactex/) or `brew install tectonic`)

---

## First-Time Installation (macOS Quarantine Clean)

Because `TexEditor.app` is ad-hoc signed rather than notarized with an Apple Developer ID, macOS Gatekeeper attaches a `com.apple.quarantine` attribute when downloading `.zip` releases in a browser (which causes an *"Apple could not verify"* or *"TexEditor is damaged and can't be opened"* prompt).

On your **first** install:

1. Download `TexEditor-macos-arm64.zip` (or `universal` / `x86_64`) from [Releases](https://github.com/msgr0/texeditor-releases/releases/latest).
2. Unzip the archive and drag `TexEditor.app` into `/Applications`.
3. Open **Terminal** and clear the quarantine attribute once:
   ```bash
   xattr -cr /Applications/TexEditor.app
   ```
4. Launch `TexEditor.app` normally.

---

## Updating

Once installed, you do **not** need to download from the browser or run `xattr` again:

- In the app, click **TexEditor ▸ Check for Updates…** (or open **Settings ▸ General ▸ Check for Updates…**, or use the **Check for Updates…** link on the welcome sidebar).
- TexEditor checks this repository for a newer release, verifies its SHA-256 checksum and bundle signature, replaces `TexEditor.app` in place, clears quarantine automatically, and relaunches.

---

## Verifying Downloads Manually (Optional)

Every release includes a `.sha256` checksum file alongside the `.zip`:

```bash
shasum -a 256 -c TexEditor-macos-arm64.zip.sha256
```
