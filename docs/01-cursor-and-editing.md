# Part 1: Cursor Movement & Line Editing

If you have ever typed a long command—like `npx create-next-app@latest --typescript --tailwind my-app`—and noticed a typo right at the beginning, you know the pain of holding down the **Left Arrow** key for ten seconds while watching your cursor crawl backward one character at a time.

You do not have to live like that. The terminal has a small set of shortcuts that let you jump across a line in a single keystroke and delete whole words or entire lines instantly.

> **Quick Note on `Ctrl` vs `Cmd` on macOS:**
> Even on a Mac, **cursor and editing shortcuts inside the terminal use `Ctrl`**, not `Cmd`. Your `Cmd` key is for macOS app-level actions like `Cmd+C` (copy), `Cmd+V` (paste), and `Cmd+T` (new tab). Everything else in this guide uses `Ctrl` or `Option`/`Alt`.

---

## 1. Jump to the Start or End of the Line

These two shortcuts are the single biggest time-savers for beginners.

| Shortcut | What it does | Memory trick |
| :--- | :--- | :--- |
| `Ctrl + A` | Jump to the **start** of the line | **A** is the start of the alphabet |
| `Ctrl + E` | Jump to the **end** of the line | **E** stands for **E**nd |

### Real-World Example

Suppose you typed:

```bash
python3 scripts/process_data.py --input data.csv --output clean.csv
```

You hit `Enter`, and the terminal says: `Permission denied` or `python3: command not found`—or you realize you forgot `sudo` or `uv run` at the very front.

1. Press the **Up Arrow** to bring the command back.
2. Press **`Ctrl + A`**—your cursor teleports to the `p` in `python3`.
3. Type `uv run ` (with a space).
4. Press **`Ctrl + E`** if you want to add `--verbose` at the end.
5. Press `Enter`.

Total time: 2 seconds instead of 15 seconds of holding an arrow key.

---

## 2. Move One Word at a Time

Sometimes the typo is in the middle of the command, not at the very start or end. Moving one word at a time is much faster than moving one character at a time.

- **Linux / Windows (WSL, Git Bash):** `Ctrl + Left Arrow` and `Ctrl + Right Arrow` (also `Alt + B` for Back, `Alt + F` for Forward).
- **macOS Terminal / iTerm2:** `Option + Left Arrow` and `Option + Right Arrow` (if `Option` is not working in macOS Terminal, open **Terminal → Settings → Profiles → Keyboard** and check **"Use Option as Meta key"**).

### Real-World Example

You typed:

```bash
git commit -m "Fix typo in README" --no-verfiy
```

You notice `verfiy` is misspelled. Instead of tapping Backspace 8 times:
1. Press `Option + Left` (Mac) or `Ctrl + Left` (Windows/Linux) once to jump to the start of `verfiy`.
2. Fix the spelling to `verify`.
3. Press `Enter`.

---

## 3. Delete Whole Words (Instead of Holding Backspace)

Holding Backspace to erase a long file path is slow and annoying. Use these instead:

| Shortcut | What it does |
| :--- | :--- |
| `Ctrl + W` | Delete the **word before** the cursor |
| `Alt + D` (or `Esc` then `D`) | Delete the **word after** the cursor |

### Real-World Example

You typed:

```bash
cd ~/Documents/projects/old-experiment-folder
```

You meant to go to `~/Documents/projects/new-app`.
1. Press **`Ctrl + W`** once. In most shells, it deletes `old-experiment-folder` (or up to the `/`).
2. Type `new-app` and press `Enter`.

---

## 4. Clear the Line (Before or After the Cursor)

When a command goes completely off the rails, do not hold Backspace. Wipe it cleanly.

| Shortcut | What it does |
| :--- | :--- |
| `Ctrl + U` | Delete everything **from the cursor to the start** of the line |
| `Ctrl + K` | Delete everything **from the cursor to the end** of the line |

> **Important:** In Bash and Zsh, `Ctrl + U` and `Ctrl + K` do not just delete text—they **cut** it into a temporary terminal clipboard. You can paste it back with **`Ctrl + Y`** (called "yank").

### Real-World Example: The "Oops, Wrong Directory" Save

You just spent 20 seconds typing a complex `ffmpeg` or `curl` command, and then you realize you are in the wrong folder:

1. Press **`Ctrl + U`** (or `Ctrl + A` then `Ctrl + K`) to cut the entire command. Your line is now empty.
2. Type `cd ~/Downloads` and press `Enter`.
3. Press **`Ctrl + Y`** to paste your exact command right back onto the prompt.
4. Press `Enter` to run it in the right folder.

---

## 5. Undo a Mistake on the Command Line

Yes, the terminal has an **Undo** shortcut!

- **`Ctrl + _` (Control + Underscore)** or **`Ctrl + X` then `Ctrl + U`**: Undoes your last editing action on the current line.

If you accidentally pressed `Ctrl + W` or `Ctrl + U` and wiped out something you wanted to keep, press `Ctrl + _` (on most keyboards that is `Ctrl + Shift + -`) and it comes right back.

---

## Quick Summary

- **`Ctrl + A` / `Ctrl + E`**: Start / End of line.
- **`Option + Left/Right`** (Mac) or **`Ctrl + Left/Right`** (Win/Linux): Jump by word.
- **`Ctrl + W`**: Delete previous word.
- **`Ctrl + U` / `Ctrl + K`**: Cut to start / cut to end.
- **`Ctrl + Y`**: Paste what you just cut.

**Next up:** [Part 2: History & Tab Completion](02-history-and-tab-completion.md) — how to stop retyping commands altogether.
