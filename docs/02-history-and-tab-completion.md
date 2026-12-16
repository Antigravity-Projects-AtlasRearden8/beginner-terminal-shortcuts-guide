# Part 2: History & Tab Completion

The best typists in the terminal are not fast typists—they barely type at all. They let the shell finish filenames for them, and they pull old commands out of history in two seconds.

---

## 1. `Tab`: Your Best Friend in the Terminal

If you remember only **one** shortcut from this entire manual, make it **`Tab`**.

When you press `Tab` while typing a command, folder name, or filename, the terminal **autocompletes** it for you.

### How It Works

Suppose you have a file called `very-long-quarterly-report-2026.csv` in your folder.
1. Type `cat very`
2. Press **`Tab`**.
3. The terminal immediately fills in `cat very-long-quarterly-report-2026.csv`.

### What If Nothing Happens When You Press `Tab`?

That means there are **multiple** files starting with what you typed. Press **`Tab` a second time** (or once in Zsh), and the terminal will list all matching options so you can see them, type one more letter, and press `Tab` again.

### Why `Tab` Prevents Typos

If `Tab` does **not** autocomplete a filename, it almost always means:
- You are in the wrong folder, or
- You misspelled the start of the filename.

Using `Tab` catches typos *before* you hit `Enter`.

---

## 2. `Up Arrow` and `Down Arrow`: Step Through Recent Commands

Every command you run is saved in your shell's history.
- **`Up Arrow`**: Show the previous command. Keep pressing to go further back.
- **`Down Arrow`**: Move forward toward the most recent command.

This is great for the last 2–5 commands you ran. For anything older than that, use `Ctrl + R`.

---

## 3. `Ctrl + R`: Search Your Command History

Imagine you ran a long Docker, `ffmpeg`, or `ssh` command three days ago. You remember it had `--port 8080` or `sqlite` in it, but you do not want to press the Up Arrow 40 times.

Use **Reverse Search**:

1. Press **`Ctrl + R`**.
2. Your prompt changes to something like `(reverse-i-search)` or `bck-i-search:`.
3. Start typing any part of the command you remember—for example, `8080`.
4. The terminal immediately shows the most recent command containing `8080`.
5. **Want an older match?** Press **`Ctrl + R`** again to cycle to the previous match.
6. **Ready to run it?** Press **`Enter`**.
7. **Want to edit it first?** Press **`Right Arrow`** (or `Ctrl + E`) to place it on your prompt without running it yet.
8. **Want to cancel the search?** Press **`Ctrl + G`** or **`Ctrl + C`**.

### Real-World Example

You ran `python3 -m http.server 8080 --directory ./dist` earlier today.
Later, you press `Ctrl + R`, type `http`, see the full command pop up, and hit `Enter`. Zero retyping.

---

## 4. `!!` and `!$`: Two-Character History Superpowers

Once you get comfortable with `Tab` and `Ctrl + R`, these two tiny shortcuts feel like magic:

### `!!` — "Run the last command again"

Most common use case: you ran a command that needed `sudo` (admin permissions) on Linux or macOS, and it failed with `Permission denied`.

Instead of retyping the whole command:

```bash
sudo !!
```

The shell replaces `!!` with your entire previous command and runs it with `sudo`.

### `!$` — "The last argument of the previous command"

Suppose you just created a new folder:

```bash
mkdir my-awesome-project
```

Now you want to `cd` into it. Instead of typing `my-awesome-project` again:

```bash
cd !$
```

`!$` expands to `my-awesome-project`, so it runs `cd my-awesome-project`.

---

## 5. Common Questions & Troubleshooting

### "Why didn't `Tab` autocomplete my file?"

There are three common reasons:
1. **Case sensitivity:** On Linux and most macOS setups, `Readme.md` and `readme.md` are different. If you type `cat read` and press `Tab`, it might not match `README.md`.
2. **Spaces in filenames:** If a file is named `my notes.txt`, type `cat my` and press `Tab`. The shell will automatically escape the space for you as `cat my\ notes.txt`.
3. **You are in the wrong folder:** Run `pwd` (print working directory) and `ls` to check where you actually are before assuming a file is missing.

### "Can I see my recent history as a numbered list?"

Yes! Type `history` and press `Enter`. You will see a numbered list of your recent commands. If you see a command at number `142` that you want to run again, type `!142` and press `Enter`.

### "What if I want to clear a sensitive command from history?"

If you accidentally pasted an API key or password into the terminal, you can clear your current session's history or avoid saving commands by starting a command with a **leading space** (in Bash and Zsh with default settings, commands starting with a space are not saved to history).

---

## Quick Summary

- **`Tab`**: Autocomplete commands, folders, and filenames.
- **`Up` / `Down` Arrows**: Cycle through recent commands.
- **`Ctrl + R`**: Search your entire command history by typing any keyword.
- **`!!`**: Repeat the last command (great with `sudo !!`).
- **`!$`**: Reuse the last word/argument from the previous command.

**Previous:** [Part 1: Cursor Movement & Line Editing](01-cursor-and-editing.md)
**Next up:** [Part 3: Copy, Paste & Process Control](03-copy-paste-signals-and-panes.md) — how to avoid the `Ctrl+C` trap.
