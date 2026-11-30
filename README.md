# Simple PDF Reader

Portable PDF viewer built with Rust, [egui](https://github.com/emilk/egui) and [MuPDF](https://mupdf.com/). It builds on Linux (X11/Wayland) and Windows; the Windows release is a single 12 MB exe.

[![Download](https://img.shields.io/badge/Download-Windows%20exe-blue?style=for-the-badge)](https://github.com/bc1qwerty/simple-pdf-reader/releases/latest/download/SimplePDFReader.exe)

## Features

### Viewing
- View modes: single page, continuous scroll, dual page (side by side)
- Zoom: pinch, Ctrl+scroll (centered on the cursor), presets 50% to 300%, Fit Width, Fit Page
- Rotate pages 90° either way
- Fullscreen (F11), dark/light mode (Ctrl+D)

### Navigation
- Prev/Next, page number input, PageUp/Down, Home/End, Space
- Table of contents sidebar with collapsible outline
- Bookmarks, kept across sessions
- Search (Ctrl+F) with highlighted results, F3/Shift+F3 to move between them
- Go to page dialog (Ctrl+G)
- Internal PDF links jump in place, external links open in the browser
- Mouse back/forward buttons change pages
- Remembers the last reading position per file

### Editing
- Text selection: drag to select in reading order, copied to the clipboard automatically
- Extract pages (Ctrl+E): type `1, 3, 5-8` to extract in any order, duplicates and reverse ranges allowed
- Copy (Ctrl+C), select all text on the page (Ctrl+A)

### Compatibility
- Password-protected PDFs open with a password dialog
- Scanned (image-only) PDFs render through MuPDF
- Filenames in Korean, Japanese, Chinese, Arabic, Thai and Hindi display correctly
- MuPDF handles complex layouts, embedded fonts and forms

### Portable
- Single .exe with no installer, dependencies or runtime
- Settings are saved as `simple-pdf-reader-config.json` next to the exe
- File → "Set as Default PDF Viewer" registers it in Windows Settings
- Right-click menu: Copy, Select All, Fit Width/Page, Properties
- Print (Ctrl+P) opens the system print dialog

## Download

[SimplePDFReader.exe](https://github.com/bc1qwerty/simple-pdf-reader/releases/latest/download/SimplePDFReader.exe) (~12 MB), Windows 10 / 11.

On first run Windows SmartScreen may warn. Click "More info" → "Run anyway".

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+O` | Open file |
| `Ctrl+W` | Close document |
| `Ctrl+F` | Search |
| `Ctrl+G` | Go to page |
| `Ctrl+E` | Extract pages |
| `Ctrl+H` | Toggle Hand / Text select mode |
| `Ctrl+M` | Cycle view modes (Single → Scroll → Dual) |
| `Ctrl+R` | Rotate clockwise |
| `Ctrl+Shift+R` | Rotate counterclockwise |
| `Ctrl+B` | Toggle bookmark |
| `Ctrl+D` | Toggle dark / light mode |
| `Ctrl+P` | Print |
| `Ctrl+I` | Document properties |
| `Ctrl+C` | Copy selected text |
| `Ctrl+A` | Select all text on page |
| `Space` | Next page |
| `Shift+Space` | Previous page |
| `F3` / `Shift+F3` | Next / previous search result |
| `F11` | Fullscreen |
| `+` / `-` | Zoom in / out |
| `Ctrl+Scroll` | Zoom at cursor |

## Build from Source

### Requirements
- [Rust](https://rustup.rs/) (stable)
- [LLVM](https://releases.llvm.org/) (for MuPDF bindgen)
- Windows: Visual Studio Build Tools with the C++ workload

### Build

```bash
# Linux
cargo build --release

# Windows (PowerShell)
$env:LIBCLANG_PATH = "C:\Program Files\LLVM\lib"
cargo build --release
```

On Windows you can also run `build-windows.bat`, which checks for Rust and installs LLVM through winget if missing.

With MSVC, mupdf 0.6.0 fails on `max_align_t`. `patch-mupdf-windows.ps1` patches the crate source in the cargo registry.

Output: `target/release/SimplePDFReader.exe` (~12 MB)

### Command Line

```
SimplePDFReader.exe                  # Open viewer
SimplePDFReader.exe document.pdf     # Open a specific PDF
SimplePDFReader.exe --register       # Set as default PDF viewer
SimplePDFReader.exe --unregister     # Remove file association
```

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Rust |
| GUI | [egui](https://github.com/emilk/egui) 0.33 + glow (OpenGL) |
| PDF Engine | [MuPDF](https://mupdf.com/) 0.6 |
| Clipboard | arboard |
| File Dialog | rfd |

## Architecture

```
src/
├── main.rs              # Entry point, window setup, file association
├── app.rs               # Main app state machine (eframe::App)
├── backend/
│   ├── mod.rs           # PdfBackend / PdfDocument traits
│   └── mupdf_backend.rs # MuPDF implementation
├── render/
│   ├── mod.rs           # Pixmap → egui texture conversion
│   ├── cache.rs         # LRU texture cache (30 entries)
│   └── pipeline.rs      # Async worker thread + queue drain
├── state/
│   ├── mod.rs           # ViewportState, TextSelection, InertialScroll
│   └── settings.rs      # JSON config (bookmarks, recent files, window size)
└── ui/
    ├── toolbar.rs        # Menu bar + compact toolbar
    ├── sidebar.rs        # TOC / Bookmarks panel
    └── search_bar.rs     # Search input + navigation
```

Design notes:
- The `PdfBackend` trait leaves room to swap MuPDF for PDFium.
- A worker thread renders pages while the UI shows the old texture scaled up, then swaps it in when ready (the SumatraPDF approach, no debounce).
- Rapid zoom requests are collapsed so only the latest one renders.
- Visible pages are found by binary search, O(log n) instead of O(n).

## License

AGPL-3.0 (required by the MuPDF dependency)

## Links

- Website: [apps.txid.uk](https://apps.txid.uk/ko/simple-pdf-reader/)
- Issues: [GitHub Issues](https://github.com/bc1qwerty/simple-pdf-reader/issues)
