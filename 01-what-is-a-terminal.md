# 01 — What is a Terminal?

## The short version

A terminal is a way to talk to your computer using text instead of clicking.

Instead of double-clicking a folder to open it, you type `cd Documents` and press Enter. Same result, different method.

## Why do I need this?

Claude Code (the AI assistant) lives in the terminal. There's no app icon to double-click. You open a terminal, type a command, and start talking to it.

Think of it like this:
- **Normal apps** = going to a restaurant with a menu and pictures
- **Terminal** = calling the restaurant and telling them what you want

Both get you food. The phone is just more direct.

## Opening a Terminal on Windows

You need **Git Bash** — a terminal that speaks the same language as Mac and Linux.

### Step 1: Install Git for Windows

1. Go to https://git-scm.com/download/win
2. Download the installer
3. Run it — click "Next" through everything (defaults are fine)
4. This installs both Git (a tool for saving your work) and Git Bash (the terminal)

### Step 2: Open Git Bash

- Press the **Windows key**
- Type **"Git Bash"**
- Click it

You'll see a black window with something like:

```
pweer@MSI MINGW64 ~
$
```

That's it. You're in. The `$` is the terminal waiting for you to type something.

### What am I looking at?

```
pweer@MSI MINGW64 ~
$
```

| Part | Meaning |
|------|---------|
| `pweer` | Your username |
| `MSI` | Your computer's name |
| `MINGW64` | The type of terminal (ignore this) |
| `~` | Where you are right now (`~` means your home folder) |
| `$` | "I'm ready, type something" |

## The golden rule

**You can't break your computer by typing wrong commands.** The worst that happens is an error message. Just try again.

(OK, there are a few dangerous commands, but we'll tell you which ones to avoid. For now, relax.)

---

**Next**: [02 - Your First Commands](./02-your-first-commands.md) — let's type some things
