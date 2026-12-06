<div align="center">
  <h1>TexEditor</h1>
  <p><em>A fast, native macOS LaTeX editor built with SwiftUI, TextKit 2 (STTextView), PDFKit, and SyncTeX.</em></p>
  <p>
    <img src="https://img.shields.io/badge/macOS-14%2B-111111?style=flat-square&logo=apple&logoColor=white" alt="macOS 14+" />
    <img src="https://img.shields.io/badge/LaTeX-MacTeX%20%7C%20tectonic-008080?style=flat-square&logo=latex&logoColor=white" alt="MacTeX or tectonic" />
    <img src="https://img.shields.io/badge/SyncTeX-enabled-FF9F1C?style=flat-square" alt="SyncTeX enabled" />
  </p>
  <p>
    <a href="https://github.com/msgr0/texeditor-releases/releases/latest"><strong>⬇ Download the latest release</strong></a>
  </p>
</div>

This repository hosts the **public release builds** of TexEditor. Every release ships a ready-to-run `TexEditor.app` (zipped) with a matching SHA-256 checksum, and the app updates itself from here.

---

## Contents

- [Why TexEditor](#why-texeditor)
- [Feature tour](#feature-tour)
- [Performance](#performance)
- [Installation](#installation)
- [Updating](#updating)
- [Verifying downloads](#verifying-downloads)
- [Optional command-line tools](#optional-command-line-tools)
- [Project settings](#project-settings)
- [Troubleshooting](#troubleshooting)
- [Release assets and versioning](#release-assets-and-versioning)

---

## Why TexEditor

TexEditor skips generic text-editor bloat and focuses on the LaTeX-specific workflows most editors ignore: writing with a co-author on Overleaf's git bridge, keeping a safety net under every save, reading diffs in the PDF itself, and managing citations across projects. It is a native app: no Electron runtime, no JVM, no whole-file regex passes blocking your keystrokes.

---

## Feature tour

### Writing and editing

- **Native TextKit 2 editor** with a single-pass UTF-16 lexer and incremental recoloring of only the changed blocks.
- **Editor themes** and macOS HIG typography, flared connected source tabs, and **drag-and-drop tab reordering**.
- **Floating Find & Replace HUD** with an occurrence counter, replace-in-selection and unified pane headers.
- **Outline** of sections and structure, per-file caching, and code folding.
- **Format Document / Format on Save** through `latexindent`, with protection for inline commands, display math, nested environments and brackets, verbatim, and the preamble.
- **Check Style** diagnostics through `chktex`, plus project-wide manuscript checks.
- **Spell check** with incremental, per-view state.
- **Equation preview** for math under the cursor.
- **Vim motions** for keyboard-driven editing.
- **Markdown pane** with forward sync for `.md` files in your project.

### Projects

- **Unified Open Project sheet**: open a local folder, an **Overleaf project**, or clone a **Git repository** from one place.
- **New Project on Overleaf**: create and open new Overleaf projects straight from the app.
- Saved project state (open tabs, layout, divider positions) is restored when you reopen a project.
- Shared project profile (`.texeditor.json`) is merged safely on reopen so edits are not lost, even if the file is momentarily unreadable.
- Project export that flattens your manuscript.

### PDF and SyncTeX

- **Bidirectional SyncTeX** between source and PDF, with **word-level highlighting** on jumps, ⌘-click support on inactive windows and tolerance for trackpad micro-drags.
- Margin cropping, **night mode** (pooled dark-mode PDF tiles), and cancellable async PDF search.
- Builds through `latexmk` with **per-project engine profiles**: `pdfLaTeX`, `XeLaTeX`, `LuaLaTeX` or `tectonic`.
- Optional remote builds over SSH.
- PDF-derived **word counts**, with `texcount` for main-text counts on demand.

### Git and version control

- **🤝 Conflict-safe Live Git Sync (Overleaf-ready).** **Git tab ▸ Live** quietly polls upstream (for example Overleaf's git bridge) and pulls co-authors' commits without ever pushing behind your back. Untouched files fast-forward, non-conflicting lines merge undoably into your _unsaved_ buffer, and same-line collisions raise a **Review / Pull anyway / Pause** banner instead of writing conflict markers into your file.
- **⏪ Zero-risk `jj` save and build timeline.** Turn on `jj` per repository and every save or build becomes a local snapshot. Use **Restore to Here** (and **Undo Restore**) to go back without touching a single Git commit or branch.
- **📄 Marked-up PDF diffs.** Compare your working copy against any commit with `latexdiff`; additions render in blue and deletions in red inside the PDF pane.
- **🔍 Git awareness as you type.** Unsaved edits show in inline word-level diff tabs against `HEAD`, branches or commits; gutter change bars update live; the status bar shows blame for your cursor line; and `.gitignore` automatically catches stray LaTeX build artifacts.

### Citations

- **Cite ▸ BibTeX** pulls references from `.bib` files, DOIs, arXiv IDs, CrossRef search or Google Scholar.
- Keys are verified and cleaned via **OpenAlex** (with CrossRef fallback).
- A shared global **`library.bib`** lets you reuse every citation across projects.
- QuickCite search and indexed duplicate detection for large bibliographies.

---

## Performance

```
Edit (.tex) ──▶ Single-pass UTF-16 lexer (incremental block recolor) ──▶ O(1) TextKit 2 layout
     │
     └──▶ Build (latexmk) ──▶ Off-main SyncTeX + pooled dark-mode PDFKit tiles
```

| Area                        | TexEditor                                                                                                                         |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **Runtime and memory**      | Native SwiftUI + AppKit/TextKit 2; LRU cap of 6 live editor views, cached decoded files, caches released on project close         |
| **Typing and highlighting** | Single-pass UTF-16 lexer, hoisted static regexes, incremental block-only recoloring, `O(1)` viewport jumps                        |
| **Large projects and `.bib`** | Parallel project scan, fingerprinted content cache, zero-copy UTF-8 `.bib` parser, indexed duplicate detection                  |
| **PDF, SyncTeX and builds** | Off-main SyncTeX lookups, async cancellable PDF search, pooled dark-mode tile buffers, coalesced file watcher that ignores aux bursts |
| **Battery**                 | Idle wakeups eliminated, hidden or occluded views skip updates, debounced preview and Markdown work on low-priority queues         |

---

## Installation

**Requirements:** macOS 14 or later, and a TeX distribution: [MacTeX](https://www.tug.org/mactex/) or `brew install tectonic`.

`TexEditor.app` is ad-hoc signed rather than notarized with an Apple Developer ID. When you download a `.zip` in a browser, macOS Gatekeeper quarantines it and may say _"Apple could not verify"_ or _"TexEditor is damaged and can't be opened"_. This is expected; clear the quarantine flag once:

1. Download `TexEditor-macos-arm64.zip` (or the `universal` / `x86_64` build if one is attached) from [Releases](https://github.com/msgr0/texeditor-releases/releases/latest).
2. Unzip it and drag `TexEditor.app` into `/Applications`.
3. In **Terminal**, run:
   ```bash
   xattr -cr /Applications/TexEditor.app
   ```
4. Launch `TexEditor.app` normally.

---

## Updating

After the first install you do not need the browser or `xattr` again:

- Choose **TexEditor ▸ Check for Updates…**, or **Settings ▸ General ▸ Check for Updates…**, or the link on the welcome sidebar.
- TexEditor checks this repository for a newer release, verifies its SHA-256 checksum and bundle signature, replaces `TexEditor.app` in place, clears quarantine automatically and relaunches.

---

## Verifying downloads

Every release includes a `.sha256` file next to the `.zip`:

```bash
shasum -a 256 -c TexEditor-macos-arm64.zip.sha256
```

---

## Optional command-line tools

Tools are discovered on your `PATH` (or **Settings ▸ Tools ▸ Custom PATH**), and several can be installed from Settings.

| Tool          | Unlocks                              | Where to get it                                                      |
| ------------- | ------------------------------------ | -------------------------------------------------------------------- |
| `latexmk`     | Building (ships with MacTeX)         | MacTeX                                                               |
| `latexindent` | **Format Document** and Format on Save | Full MacTeX, `brew install latexindent`, or **Settings ▸ Tools**   |
| `chktex`      | **Check Style** diagnostics          | Full MacTeX                                                          |
| `latexdiff`   | Marked-up PDF commit diffs           | **Settings ▸ Tools** (Homebrew)                                      |
| `texcount`    | On-demand main-text word count       | MacTeX / `PATH`                                                      |
| `tectonic`    | Alternative LaTeX engine             | **Settings ▸ Tools** (Homebrew)                                      |
| `jj`          | Save and build timeline snapshots    | **Settings ▸ Version Control** (Homebrew or SHA-256 verified download) |

SyncTeX support is bundled with the app; you do not need a separate `synctex` install.

---

## Project settings

Per-project options live in a `.texeditor.json` file at the project root, including the LaTeX engine (`pdfLaTeX`, `XeLaTeX`, `LuaLaTeX`, `tectonic`) and saved project state. It is safe to commit if you want collaborators to share engine settings.

---

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| _"TexEditor is damaged and can't be opened"_ | Run `xattr -cr /Applications/TexEditor.app` once (see [Installation](#installation)). |
| Build fails with _command not found_ | Install MacTeX or tectonic, or add the tool's folder under **Settings ▸ Tools ▸ Custom PATH**. |
| Format Document is disabled | Install `latexindent` (see the tools table). |
| Marked-up PDF diff does nothing | Install `latexdiff` from **Settings ▸ Tools**. |
| Update check fails | Check your connection, or download the zip manually from [Releases](https://github.com/msgr0/texeditor-releases/releases/latest) and verify its checksum. |

Found a bug? Open an issue in this repository with your macOS version, the TexEditor version (**TexEditor ▸ About**) and steps to reproduce.

---

## Release assets and versioning

- Releases are tagged `vMAJOR.MINOR.PATCH`; bugfix releases bump the patch number.
- Each release contains `TexEditor-macos-<arch>.zip` and `TexEditor-macos-<arch>.zip.sha256`.
- Release notes list user-visible changes only.
