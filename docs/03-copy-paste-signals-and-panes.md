# Part 3: Copy, Paste & Process Control

If there is one moment that confuses every single terminal beginner, it is this:

You highlight an error message in your terminal, press **`Ctrl + C`** to copy it... and instead of copying, your running server **crashes** and prints `^C`.

That is not a bug. In the terminal, `Ctrl + C` has meant **"Cancel / Interrupt"** since the 1970s—long before `Ctrl + C` meant "Copy" in desktop apps.

Here is how copy, paste, clearing, and stopping programs actually work.

---

## 1. How to Copy and Paste Without Killing Your Program

The exact shortcut depends on your operating system:

| Operating System | Copy | Paste |
| :--- | :--- | :--- |
| **macOS** (Terminal, iTerm2) | `Cmd + C` | `Cmd + V` |
| **Linux** (GNOME Terminal, Konsole, etc.) | `Ctrl + Shift + C` | `Ctrl + Shift + V` |
| **Windows Terminal / WSL / Git Bash** | `Ctrl + Shift + C` (or `Ctrl + C` when text is selected, depending on settings) | `Ctrl + Shift + V` (or right-click) |

> **Pro Tip for Linux & Windows:** Adding **`Shift`** (`Ctrl + Shift + C` and `Ctrl + Shift + V`) is the universal rule in modern Linux and Windows terminals. When you hold `Shift`, the terminal knows you mean **Copy/Paste**, not **Cancel**.

---

## 2. `Ctrl + C`: Stop (Interrupt) a Running Command

When a command is stuck, taking too long, or running a local dev server (`npm run dev`, `python3 -m http.server`, `ping google.com`) and you want it to stop:

- Press **`Ctrl + C`**.

This sends an **interrupt signal** (`SIGINT`) to the program, telling it to stop cleanly and return you to the prompt.

### Also Useful: Cancel What You Are Typing

If you typed half a messy command and just want a fresh prompt without running it, press **`Ctrl + C`**. It cancels the current line and gives you a clean new line.

---

## 3. `Ctrl + L`: Clear the Screen

After running a few commands, your terminal window fills up with old logs and error messages.

- Press **`Ctrl + L`** to clear the screen and put your prompt neatly at the top.

Unlike typing `clear` and pressing `Enter`, `Ctrl + L` works **even if you are already halfway through typing a command**—it keeps what you typed and just cleans up the screen above it.

---

## 4. `Ctrl + D`: Exit / End-of-File

When you are done with a terminal session, a Python/Node interactive shell, or an SSH connection:

- Press **`Ctrl + D`** on an empty line.

It sends **End-of-File (EOF)**, which is the polite way to say "I'm done, close this." It is much faster than typing `exit` and pressing `Enter`.

---

## 5. `Ctrl + Z`: Pause (Suspend) a Program

Sometimes you press **`Ctrl + Z`** by accident (thinking it is "Undo"!) and see something like:

```text
[1]+  Stopped                 python3 my_script.py
```

`Ctrl + Z` does **not** undo—it **pauses** the running program and puts it in the background.

If you did this by accident:
- Type **`fg`** (foreground) and press `Enter` to resume the program right where it left off.
- Or type **`kill %1`** if you actually wanted to close it.

---

## 6. `Ctrl + S` and `Ctrl + Q`: The "Frozen Terminal" Trap

Have you ever had your terminal suddenly stop responding to any keystrokes? You type, nothing appears, and you think it crashed.

You probably hit **`Ctrl + S`** by accident (thinking "Save"). In older terminal protocols, `Ctrl + S` means **Pause screen output** (`XOFF`).

- **The fix:** Press **`Ctrl + Q`** to unfreeze it (`XON`).

---

## Quick Summary

- **Copy / Paste**: `Cmd + C / V` (Mac) or `Ctrl + Shift + C / V` (Linux / Windows Terminal).
- **`Ctrl + C`**: Stop a running program or cancel the current line.
- **`Ctrl + L`**: Clear the screen (keeps what you are typing).
- **`Ctrl + D`**: Exit the current shell/session.
- **`Ctrl + Z`**: Pause a program (`fg` brings it back).
- **`Ctrl + Q`**: Unfreeze a terminal if `Ctrl + S` froze it.

**Previous:** [Part 2: History & Tab Completion](02-history-and-tab-completion.md)
**Next up:** [Part 4: 15-Minute Practice Checklist](04-practice-checklist.md) — put all of these into muscle memory.
