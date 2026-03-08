# 07 — Common Problems

Quick reference for things that go wrong. Find your error, follow the fix.

---

## "Your account does not have access to Claude Code. Please run /login."

**What happened**: An expired key card is blocking your valid one.

**Fix**:
```bash
rm ~/.claude/.credentials.json
```

Then try again. If you set up the alias from Chapter 06, this is handled automatically.

**Still not working?** The token itself might be expired. Ask the token owner for a new one.

---

## "command not found: claude"

**What happened**: Claude Code isn't installed, or the terminal can't find it.

**Fix**:
1. Check if it's installed:
```bash
npm list -g @anthropic-ai/claude-code
```

2. If not installed:
```bash
npm install -g @anthropic-ai/claude-code
```

3. If installed but still not found — close Git Bash and reopen it. The system PATH might not have updated.

---

## "command not found: node" or "command not found: npm"

**What happened**: Node.js isn't installed or the terminal doesn't know where it is.

**Fix**:
1. Install Node.js from https://nodejs.org (LTS version)
2. **Close and reopen Git Bash** — this is important, Git Bash won't find newly installed programs until you restart it

---

## "command not found: myname" (your alias)

**What happened**: The alias wasn't loaded.

**Fix**:
```bash
source ~/.bashrc
```

Or just close Git Bash and reopen it.

---

## Claude starts but uses the wrong account

**What happened**: There's a cached login from a different account.

**Fix**:
```bash
rm ~/.claude/.credentials.json
claude auth logout
```

Then start Claude with your alias or token.

**Check who you're logged in as**:
```bash
claude auth status
```

---

## "EACCES: permission denied"

**What happened**: You're trying to install something in a protected folder.

**Fix** — Install with a user-level prefix:
```bash
npm install -g @anthropic-ai/claude-code --prefix ~/.local
```

Or on Windows, running Git Bash as Administrator usually fixes it (right-click Git Bash > "Run as administrator").

---

## Terminal says "History restored"

**What happened**: Nothing wrong. Git Bash is just telling you it remembers your previous commands. Press Enter and continue.

---

## I closed the terminal and lost my conversation

**What happened**: Closing the terminal ends the Claude session. But your conversations are saved.

**Fix**: Start Claude and continue where you left off:
```bash
claude --continue
```

Or pick from a list of past conversations:
```bash
claude --resume
```

---

## Everything was working, then I updated Claude Code, and now it's broken

**What happened**: Updates sometimes change how things work.

**Fix**:
1. Check the version:
```bash
claude --version
```

2. If it's a major update, your credentials cache might be stale:
```bash
rm ~/.claude/.credentials.json
```

3. If the alias format changed, check: https://docs.anthropic.com/en/docs/claude-code

---

## Claude is slow or seems stuck

**What happened**: Could be network issues, or Claude is thinking about something complex.

**Things to try**:
- Wait a bit — complex tasks take time
- Press `Ctrl+C` to cancel the current action
- Type `/clear` to reset the conversation
- Exit (`/exit`) and start fresh

---

## I accidentally deleted something / something went wrong

**Don't panic.**

If you're in a git repository (most Oracle projects are), your work is probably saved:

```bash
git status        # See what changed
git log --oneline # See recent saves
git diff          # See what's different
```

If you need to undo:
```bash
git checkout -- filename    # Undo changes to one file
```

If you're NOT in a git repo and deleted a file — check your Recycle Bin (Windows) or Trash (Mac). Terminal `rm` is permanent, but Windows sometimes has backups.

---

## The golden rule of troubleshooting

**Close Git Bash. Reopen it. Try again.**

This fixes more problems than you'd expect. It reloads your settings, refreshes your PATH, and clears any weird state.

If that doesn't work, delete the credentials cache:

```bash
rm ~/.claude/.credentials.json
```

If THAT doesn't work, ask for help.

---

## Getting help

- **Inside Claude Code**: Type `/help`
- **Claude Code issues**: https://github.com/anthropics/claude-code/issues
- **Oracle community**: Ask your Oracle admin or the person who set you up
