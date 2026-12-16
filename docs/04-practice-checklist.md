# Part 4: 15-Minute Practice Checklist

Reading about shortcuts is helpful, but **muscle memory** only happens when your fingers actually do them.

Open your terminal right now and work through these 4 short drills. It takes about 15 minutes, and you will use these moves for the rest of your life.

> **Prefer an interactive checklist?** Open [index.html](../index.html) in your browser to check off each item and track your progress.

---

## Drill 1: Cursor Jumping (3 minutes)

1. Type this exact line (do **not** press `Enter` yet):
   ```bash
   echo "hello world from my terminal"
   ```
2. Press **`Ctrl + A`** — confirm your cursor jumped to the `e` in `echo`.
3. Press **`Ctrl + E`** — confirm your cursor jumped to the very end.
4. Jump back one word at a time using **`Option + Left`** (Mac) or **`Ctrl + Left`** (Windows/Linux).
5. Press **`Ctrl + C`** to cancel the line without running it.

---

## Drill 2: Deleting & Undoing (3 minutes)

1. Type:
   ```bash
   ls ~/Documents/projects/my-old-folder
   ```
2. Press **`Ctrl + W`** — watch `my-old-folder` disappear in one keystroke.
3. Press **`Ctrl + U`** — watch the rest of the line disappear.
4. Press **`Ctrl + Y`** — watch the line come right back!
5. Press **`Ctrl + C`** to clear the prompt.

---

## Drill 3: History & Tab Completion (5 minutes)

1. Run a harmless command:
   ```bash
   echo "practice run 1"
   ```
2. Run another command:
   ```bash
   pwd
   ```
3. Press **`Up Arrow`** twice to see `echo "practice run 1"` again.
4. Press **`Ctrl + C`** to clear it.
5. Now press **`Ctrl + R`**, type `practice`, and watch your `echo` command appear. Press **`Enter`** to run it.
6. Type `cd ` (with a space) and press **`Tab`** twice to see the folders in your current directory. Press **`Ctrl + C`** when done.

---

## Drill 4: Screen & Process Control (4 minutes)

1. Press **`Ctrl + L`** — watch your terminal screen clear cleanly.
2. Start a harmless repeating command:
   ```bash
   ping 127.0.0.1
   ```
   *(On Windows Git Bash/WSL or Linux/Mac, this pings your own computer.)*
3. Press **`Ctrl + C`** to stop it cleanly.
4. Press **`Ctrl + L`** one more time to leave yourself a tidy workspace.

---

## Printable Master Checklist

- [ ] `Ctrl + A` — Jump to start of line
- [ ] `Ctrl + E` — Jump to end of line
- [ ] `Option + Left/Right` (Mac) or `Ctrl + Left/Right` (Win/Linux) — Move by word
- [ ] `Ctrl + W` — Delete previous word
- [ ] `Ctrl + U` — Cut to start of line
- [ ] `Ctrl + K` — Cut to end of line
- [ ] `Ctrl + Y` — Paste cut text
- [ ] `Tab` — Autocomplete filename or command
- [ ] `Ctrl + R` — Search command history
- [ ] `!!` — Repeat last command
- [ ] `!$` — Reuse last argument
- [ ] `Cmd + C / V` (Mac) or `Ctrl + Shift + C / V` (Win/Linux) — Copy & Paste
- [ ] `Ctrl + C` — Stop running program / cancel line
- [ ] `Ctrl + L` — Clear screen
- [ ] `Ctrl + D` — Exit shell

**Back to:** [README](../README.md) | [Part 1](01-cursor-and-editing.md) | [Part 2](02-history-and-tab-completion.md) | [Part 3](03-copy-paste-signals-and-panes.md)
