# Beginner Terminal Shortcuts Guide

A plain-English manual and interactive static site for everyday terminal shortcuts—written so you can stop mashing arrow keys, stop accidentally killing your local server with `Ctrl+C`, and actually enjoy working in the command line.

Built for beginners, career-switchers, and AI hobbyists on **macOS**, **Windows (Terminal / WSL / Git Bash)**, and **Linux**.

## What's Inside

- **Interactive Static Site ([index.html](index.html))**: Works 100% offline. Includes a macOS vs. Windows/Linux toggle, searchable shortcut cards with real examples, and a clickable practice checklist that saves your progress in your browser.
- **4-Part Beginner Manual (`docs/`)**:
  1. [Cursor Movement & Line Editing](docs/01-cursor-and-editing.md) — Jump to the start/end of a line, delete whole words, and fix typos without holding down the Left Arrow key.
  2. [History & Tab Completion](docs/02-history-and-tab-completion.md) — Let the terminal finish filenames for you, search past commands with `Ctrl+R`, and reuse yesterday's long command in two keystrokes.
  3. [Copy, Paste & Process Control](docs/03-copy-paste-signals-and-panes.md) — Avoid the `Ctrl+C` trap, copy/paste reliably on your OS, clear clutter, and safely stop or exit programs.
  4. [15-Minute Practice Checklist](docs/04-practice-checklist.md) — A hands-on drill you can run in your own terminal to build muscle memory.

## Usage

### Option 1: Open the interactive site directly

No build step or internet connection required:

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows (PowerShell)
start index.html
```

### Option 2: Serve locally with Python

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser.

### Option 3: Read the Markdown manual

Open [docs/01-cursor-and-editing.md](docs/01-cursor-and-editing.md) in your editor, terminal, or Markdown viewer and work through the four guides in order.

## License & Credits

MIT License — see [LICENSE](LICENSE).

Created by **Asdale Dynamics, LLC** (2026).
