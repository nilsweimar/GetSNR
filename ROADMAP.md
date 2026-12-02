# GetSNR Roadmap

> **Status:** Agreed plan, 2026-12-01. This is a living document: it is updated whenever a phase starts, finishes, or a decision changes.
> **Current version:** 1.7.6.7 (Tkinter, macOS only)
> **Target:** 2.0.0 (PySide6, macOS / Windows / Linux), then 2.x science features

---

## 1. Goals

1. **Trustworthy measurements.** Every SNR/CNR value is computed the same way everywhere, the method is documented with references, and the math is covered by automated tests.
2. **Professional open-source project.** Clear README, changelog, releases with downloadable apps, contribution guidelines, citable via DOI, and good enough to show in job applications.
3. **Cross-platform and portable.** Ready-to-run downloads for macOS, Windows and Linux, so nobody needs Python or PyInstaller.
4. **Maintainable code.** Separate, documented modules instead of one 3,200-line file, so that new features (including `.mat` support, ADC analysis and the thesis scripts) are straightforward to add.

## 2. Key decisions

| Topic | Decision | Reason |
|---|---|---|
| GUI framework | **PySide6 + pyqtgraph** from 2.0 onward. The 1.7.x line stays on Tkinter and only gets bug fixes. | Fast image display, built-in ROI and plot tools (including log axes), multiple windows, HiDPI and a native look on all platforms. PySide6 is LGPL, so it's compatible with MIT. |
| Versioning | **Semantic Versioning** (`MAJOR.MINOR.PATCH`). The experimental 1.8.0 is never released under that number. | It's the standard scheme people expect, and the 1.8.0 name is already taken by the experimental build. |
| Documentation | Markdown in `docs/` → website via **MkDocs (Material)** on **GitHub Pages** → the same files are **bundled offline in the app**. The PDF cheat sheet is generated at build time. The shortcut list is generated from the code. | One source and three outputs. Help works without internet and can never go out of sync with the app. |
| Distribution | **GitHub Releases**, built automatically by **GitHub Actions** for all three OSes. The builds are unsigned, and the first-launch steps for the security warnings are documented. | No paid signing accounts. PyInstaller can't build Windows apps on a Mac, so the builds have to run on GitHub. |
| Scope of the app | Research tool, **not for clinical/diagnostic use**. This is stated in the README, the docs and the About box. | Legal clarity for a medical-imaging tool. |
| License | MIT (unchanged). | Already in place, and all planned dependencies (PySide6 LGPL, pyqtgraph MIT, NumPy/SciPy BSD, pydicom/nibabel MIT) are compatible. |
| Audience | Own lab first, but public and portfolio-ready. | Determines how much polish goes into docs and releases. |
| Workflow | Nils commits. Claude prepares the files plus exact step-by-step instructions (clicks/commands). | Nils is learning GitHub along the way. |
| Features dropped | "Export Project History PDF" is replaced by `CHANGELOG.md` and the docs. The hard-coded help text and cheat-sheet drawing code move into `docs/`. | Less code, fewer places to update the version number. |

## 3. Phase overview

| Phase | Name | Result / Release | Covers from the wish list |
|---|---|---|---|
| 0 | Repository housekeeping | GitHub Release **v1.7.6.7** with Mac `.app` | Professional repo, portable Mac version, patch notes / history (start) |
| 1 | Measurement fix release | **v1.7.7** (Tkinter) | Error checks |
| 2 | Foundation (UI-independent core) | Internal milestone, no release | Code comments, single version number, error checks, documentation (start) |
| 3 | Qt interface | Internal milestone, no release | Cross-platform, multiple windows |
| 4 | `.mat` integration, packaging, docs | **v2.0.0** | 1.8.0 integration, portable versions for all OSes, handbook |
| 5 | Science features | **v2.1.0**, **v2.2.0**, … | ADC decay plots, thesis analysis scripts |
| ∞ | Ongoing | — | Changelog, Dev Diary, docs |

Phases are done in this order because each one builds on the previous one. Commenting or adding features before the restructure would be thrown away during it.

---

## Phase 0: Repository housekeeping

**Goal:** The repository looks and works like a professional project. The app's behaviour doesn't change yet.

- [ ] Choose a Git tool (GitHub Desktop recommended to start) and practise the basic loop: branch → commit → push → pull request → merge
- [ ] Add a `.gitignore` (`snr_env/`, `build/`, `dist/`, `*.spec`, `__pycache__/`, `.DS_Store`)
- [ ] Move the icon to `assets/GetSNR2.icns`
- [ ] Store the experimental 1.8.0 code on a branch `archive/1.8.0-experimental` as a reference only (never merged as-is)
- [ ] Rewrite `README.md`: what it is, a screenshot, features, download, quick start, build from source, how to cite, research-use disclaimer, license
- [ ] Add `CHANGELOG.md` ([Keep a Changelog](https://keepachangelog.com) format), starting with 1.7.6.7 as the first public release
- [ ] Add `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md` (Contributor Covenant)
- [ ] Add issue templates (bug report, feature request) and a pull-request template
- [ ] Add `CITATION.cff` and connect the repo to **Zenodo**, so every release gets a DOI
- [ ] Add the "MIT License" title line to `LICENSE`
- [ ] GitHub settings: description and topics, Milestones for Phases 1–5, labels, enable Discussions (for the Dev Diary)
- [ ] Create the first **GitHub Release v1.7.6.7** with the zipped Mac `.app` attached

**Done when:** A visitor understands the project from the README and can download a working Mac app from Releases.

---

## Phase 1: Measurement fix release (v1.7.7)

**Goal:** The numbers are correct and consistent *before* the big restructure, because the thesis results depend on them. These are small, separate fixes in the existing single file.

- [ ] **One SNR/CNR definition everywhere:** results panel, CSV log, batch volume CSV, PDF report and screenshot (see Open questions §1)
- [ ] Put the method used ("SNR = 0.655 · mean / SD_background, single-channel magnitude") in the exports
- [ ] Fix the `PixelSpacing` order (DICOM stores it as [row, column]) in the caliper and profile distances
- [ ] Clamp rectangle and ellipse ROIs to the image bounds (drawing that starts outside the image currently produces wrong masks)
- [ ] Show values of exactly `0` instead of "N/A" (check for `None` instead of truthiness)
- [ ] Apply DICOM Rescale Slope/Intercept to the pixel values
- [ ] Multi-frame DICOM: show a clear error message instead of crashing (full support in 2.0)
- [ ] Rename "Anonymize" to **"Basic de-identification"** and show a warning that dates, names and UIDs are not removed (full standard profile in 2.0)
- [ ] Add `nibabel` to `requirements.txt` so built apps really include NIfTI support
- [ ] Interim single version source: one `__version__` constant at the top of the file, used by every window and PDF
- [ ] Small cleanups (typos such as "overalys", bare `except:` around the measurement code)
- [ ] Release **v1.7.7** with the Mac `.app` and a changelog entry

**Done when:** The same ROI gives the same SNR in every output, and distances are correct for non-square pixels.

---

## Phase 2: Foundation for 2.0 (UI-independent core)

**Goal:** All math, file loading and export live in tested Python modules that don't import any GUI code. The Qt interface is then built on top of them in Phase 3.

**Project structure**
- [ ] Package layout:
  ```
  src/getsnr/
      core/     # ROI masks, statistics, SNR/CNR, distances, profiles, interpolation
      io/       # data model + loaders (DICOM, NIfTI; MAT in Phase 4)
      export/   # CSV, PDF report, PNG, de-identification
      gui/      # Qt interface (Phase 3)
  tests/
  docs/
  assets/
  ```
- [ ] Add `pyproject.toml` (dependencies, metadata, entry point)
- [ ] **Single version source:** `__version__` defined once and read by the About box, Help, PDFs and the build

**Core and data model**
- [ ] Pure functions for statistics, SNR and CNR. The method is documented with references, and the Rayleigh factor is a parameter.
- [ ] Data model `ImageVolume`: voxel array, spacing, orientation, and **metadata per frame (including b-value and gradient direction)**, so it's already prepared for the ADC features
- [ ] DICOM loader:
  - groups files by series (`SeriesInstanceUID`)
  - accepts files with any extension
  - supports multi-frame DICOM
  - applies Rescale Slope/Intercept
- [ ] NIfTI loader (`.nii`, `.nii.gz`)
- [ ] De-identification following the **DICOM PS3.15 Basic Profile**
- [ ] Settings and logs in the correct place for each platform (`platformdirs`). Several windows or instances must not overwrite each other's logs.

**Quality**
- [ ] Tests with `pytest`:
  - synthetic phantom images with a **known SNR** (Rician noise) to validate the formula
  - pydicom's bundled test files
  - NIfTI round-trip
- [ ] Linting and formatting with `ruff`, run automatically via `pre-commit`
- [ ] Type hints in `core/` and `io/`
- [ ] GitHub Actions runs the tests on **macOS, Windows and Linux** for every push and pull request
- [ ] NumPy-style docstrings, plus `docs/architecture.md` explaining how the modules fit together

**Done when:** The core is covered by tests, the GitHub checks pass on all three OSes, and nothing in `core/`, `io/` or `export/` imports GUI code.

---

## Phase 3: Qt interface (feature parity)

**Goal:** A PySide6 interface on top of the Phase 2 core that covers every feature marked "Port" in the appendix.

- [ ] Main window (`QMainWindow`): image view(s), dockable results panel, toolbar, menus
- [ ] Image view (pyqtgraph): zoom, pan, fit to window, window/level adjustment, colormaps, pixel-value readout
- [ ] ROI tools: rectangle, ellipse, freehand/polygon, magic wand; signal and noise targets; move, delete, undo/redo
- [ ] Synchronized split-screen
- [ ] Caliper, profile line plot, histograms
- [ ] 3D: slice navigation, keyframes, ROI interpolation, batch analysis running **in the background with a progress bar**
- [ ] Export dialogs, Preferences dialog
- [ ] **Multiple windows:** each window has its own data and ROIs (File → New Window)
- [ ] **One shortcut table in the code** feeds both the menus and the help. It shows ⌘ on macOS and Ctrl on Windows/Linux, and avoids OS-reserved shortcuts (⌘H, ⌘M, ⌘W).
- [ ] Light/dark mode follows the system automatically
- [ ] Help window shows the bundled docs; About reads `__version__`
- [ ] Every "Port" item in the appendix is checked off

**Done when:** The full feature set works on the developer Mac and on the Windows and Linux test PCs.

---

## Phase 4: `.mat` integration, packaging & release 2.0.0

**Goal:** The first complete cross-platform release.

**`.mat` support**
- [ ] Compare the experimental 1.8.0 with 1.7.6.7 to identify everything 1.8.0 adds
- [ ] MAT loader in `io/`: `scipy.io.loadmat` for files up to v7.2, `h5py` for v7.3, and a dialog to choose the variable when a file contains several arrays

**Packaging**
- [ ] PyInstaller spec file checked into the repo; icons for each platform (`.icns`, `.ico`, `.png`) generated from `GetSNR2.icns`
- [ ] Release workflow: pushing a tag `vX.Y.Z` builds and attaches:
  - macOS: `.app` in a `.zip` (Apple Silicon; Intel too if GitHub still offers Intel runners)
  - Windows: `.zip` of the app folder
  - Linux: `.tar.gz` (AppImage possibly later)
- [ ] First-launch instructions for Gatekeeper (macOS) and SmartScreen (Windows) in the README and docs
- [ ] Manual test checklist, run on Mac, Windows and Linux before each release

**Documentation**
- [ ] Handbook website live on GitHub Pages: installation, quick start, tutorials, a reference for every tool, a "Methods" page (SNR/CNR definitions with references), FAQ
- [ ] Offline copy of the docs bundled in the app; PDF cheat sheet generated during the build

**Release**
- [ ] Release **v2.0.0** with a Zenodo DOI and a Dev Diary post

**Done when:** A colleague without Python can download, open and use GetSNR on any of the three OSes, and find the help both online and inside the app.

---

## Phase 5: Science features (2.1+)

The details are defined when the phase starts, using the actual data and scripts.

**v2.1.0: Diffusion / ADC analysis**
- [ ] Group images by b-value and diffusion direction, using DICOM standard tags, vendor-specific tags, or `.mat` data
- [ ] Logarithmic signal-decay plot (ln(S/S₀) vs. b) for each direction: read, phase/scan and slice
- [ ] ADC fit for each direction and a comparison showing which direction is more restricted
- [ ] Export of plots and values (CSV, PNG/PDF)

**v2.2.0: Thesis analysis scripts**
- [ ] Rewrite the scripts as `getsnr.analysis` modules
- [ ] Start them from an "Analysis" menu in the app, and also make them usable from plain Python scripts (no GUI)

**Backlog / later ideas**
- Publish on PyPI (`pipx install getsnr`)
- Command-line batch mode
- Other SNR methods (e.g. the NEMA two-image difference method)

---

## Ongoing (every phase)

- **CHANGELOG:** every pull request adds a line under "Unreleased". At release time, that section becomes the GitHub release notes (= patch notes).
- **Dev Diary:** a post in GitHub Discussions (category "Dev Diary") at the end of each phase: what was done, what was learned, what's next.
- **Docs:** every new or changed feature updates `docs/` in the same pull request.
- **This roadmap:** check boxes off as tasks are done; record decisions in §2.

## Working agreement

- **Branches:** one branch per task (`fix/pixel-spacing`, `feature/mat-loader`, …) → pull request → merge into `main`. `main` must always work.
- **Releases:** a version tag (`v1.7.7`, `v2.0.0`) on `main` creates a release.
- **Version numbers:**
  - **PATCH** (1.7.**7**): bug fixes only
  - **MINOR** (2.**1**.0): new features, nothing breaks
  - **MAJOR** (**2**.0.0): breaking changes (new interface, changed shortcuts or file formats)
- **Roles:** Claude prepares files and exact instructions; Nils reviews, commits and tests on real hardware.

## Open questions (settled when the phase starts; not blocking)

1. **Phase 1, SNR/CNR definition.** Proposal for the single consistent method:
   - SNR = 0.655 · mean_signal / SD_background
   - CNR = 0.655 · |mean₁ − mean₂| / SD_background

   These are valid for single-channel magnitude images with noise measured in a signal-free background. Is that correct for your data (coil type, parallel imaging)?
2. **Phase 2:** minimum Python version (proposal: 3.11).
3. **Phase 3:** keep the loupe now that zooming is fast? Keep or simplify the per-session overrides for output folders?
4. **Phase 2/4:** are there phantom scans without patient data that can be used for tests, docs screenshots and the README?
5. **Phase 5:** scanner vendor and data format of the ADC data; what the thesis scripts compute.

---

## Appendix: Feature parity checklist (1.7.6.7 → 2.0)

**Port** = rebuild in Qt · **Port + fix** = rebuild and correct known issues · **Docs** = move into the documentation · **Drop** = remove · **Decide** = see Open questions

| Area | Feature | 2.0 plan |
|---|---|---|
| Loading | Open DICOM file, navigate folder (sorted by InstanceNumber) | Port + fix (series grouping, any extension, multi-frame) |
| Loading | Open NIfTI volume (`.nii`, `.nii.gz`) | Port |
| Loading | Split-screen second image (same dimensions) | Port |
| Loading | Hard reset / open new data | Port |
| Loading | `.mat` files (from 1.8.0) | New in Phase 4 |
| View | Zoom (wheel), pan, fit to window | Port |
| View | Window/level (right-drag), separate for image 2 | Port |
| View | Colormaps (Grayscale, Rainbow, Hot Metal, Bone, Jet) | Port |
| View | Dark mode (auto / forced) | Port (Qt follows the system) |
| View | Pixel-value readout | Port |
| View | Loupe / magnifier (2–5×) | Decide |
| ROIs | Rectangle, ellipse, freehand | Port + fix (clamping) |
| ROIs | Magic wand (Shift+click) | Port (faster implementation) |
| ROIs | Signal ROIs with colours, extended palette, ROI numbers | Port |
| ROIs | Single noise ROI, Space toggles target | Port |
| ROIs | Move (with highlight) and delete tools | Port |
| ROIs | Undo / redo | Port |
| ROIs | Keep ROIs on next image | Port |
| Measure | Mean, SD, area (px, mm²) | Port |
| Measure | SNR | Port + fix (one definition) |
| Measure | CNR for all signal pairs | Port + fix (one definition) |
| Measure | Caliper distance (mm) | Port + fix (PixelSpacing order) |
| Measure | Profile line with plot (both images) | Port + fix (PixelSpacing order) |
| Measure | ROI histograms window | Port |
| 3D | Per-slice ROI storage | Port |
| 3D | Start/end keyframes and ROI interpolation | Port (review the interpolation method) |
| 3D | Batch volume analysis → CSV + Z-profile plot | Port + fix (SNR definition, run in background) |
| Export | Screenshot PNG (Save / Save As) | Port |
| Export | PDF report (+ histogram page) | Port |
| Export | Append results to CSV log | Port |
| Export | Metadata viewer | Port |
| Export | "Anonymize" DICOM (file / folder) | Port + fix (DICOM PS3.15 Basic Profile) |
| Export | NIfTI export (slice / volume) | Port |
| Settings | Preferences (default tool, colormap, toolbar, PDF histograms) | Port |
| Settings | Output folders with per-session override | Decide (keep or simplify) |
| Settings | Show SD / show CNR toggles | Port |
| Help | Help window | Port (shows the bundled docs) |
| Help | Cheat-sheet PDF drawn in code | Docs (generated at build time) |
| Help | Project History PDF | Drop (replaced by CHANGELOG) |
| Help | About box | Port (reads `__version__`) |
| Misc | Toolbar | Port |
| Misc | Log file | Port + fix (correct location per platform, no overwriting) |
