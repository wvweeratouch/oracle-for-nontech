# 02 — Your First Commands

## The 5 commands you actually need

You don't need to memorize 100 commands. These 5 will get you through 90% of everything:

### 1. `pwd` — Where am I?

```bash
pwd
```

Output:
```
/c/Users/pweer
```

This tells you your current location. Think of it as "print working directory" — or just "where am I?"

The `/c/Users/pweer` is the same as `C:\Users\pweer` in Windows. Git Bash just writes paths with forward slashes `/` instead of backslashes `\`.

### 2. `ls` — What's here?

```bash
ls
```

Output:
```
Desktop/  Documents/  Downloads/  Music/  Pictures/
```

Lists everything in your current folder. Like opening a folder in File Explorer, but as text.

**Bonus**: `ls -la` shows hidden files too (files starting with `.` are hidden).

### 3. `cd` — Go somewhere

```bash
cd Documents
```

Changes your location. Like double-clicking a folder.

**Going back**: `cd ..` goes up one folder (like clicking the back arrow).

**Going home**: `cd ~` takes you back to your home folder, no matter where you are.

**Example journey**:
```bash
cd ~                    # Go home
cd Documents            # Go into Documents
cd Projects             # Go into Projects
cd ..                   # Back to Documents
cd ~                    # Back home
```

### 4. `mkdir` — Make a folder

```bash
mkdir my-project
```

Creates a new folder called `my-project`. That's it.

### 5. `clear` — Clean up the screen

```bash
clear
```

Clears all the text on screen. Nothing is deleted — it just gives you a fresh view.

## Putting it together

Here's a real example — create a folder for your Oracle projects:

```bash
cd ~                    # Start from home
mkdir oracle-projects   # Create a folder
cd oracle-projects      # Go into it
pwd                     # Check where you are
```

Output:
```
/c/Users/pweer/oracle-projects
```

## Tips

**Tab completion**: Start typing a folder name and press `Tab` — the terminal will auto-complete it. If you have a folder called `Documents`, just type `cd Doc` then `Tab`.

**Up arrow**: Press the up arrow key to repeat your last command. Keep pressing to go further back in history.

**Copy/paste**: In Git Bash, right-click to paste. To copy, select text with your mouse and it copies automatically.

## Commands to AVOID (for now)

| Command | Why |
|---------|-----|
| `rm -rf` | Deletes files permanently — no recycle bin |
| `sudo` | Admin mode — can change system files |
| Anything you don't understand from the internet | Just don't paste random commands |

If someone tells you to run something and you're not sure what it does — ask first.

---

**Next**: [03 - Installing Claude Code](./03-installing-claude-code.md) — getting the AI on your machine
