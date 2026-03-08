# 03 — Installing Claude Code

## What is Claude Code?

Claude Code is an AI assistant that lives in your terminal. You type questions or instructions, and it helps you — writing code, reading files, searching the internet, managing projects.

Oracle is built on top of Claude Code. Think of it like this:
- **Claude Code** = the engine
- **Oracle** = the car built around that engine (personality, memory, skills)

First, we install the engine.

## What you need

1. **Git Bash** (installed in Chapter 01)
2. **An internet connection**
3. **A Claude account** — either:
   - Your own (from claude.ai — needs a Pro/Max subscription)
   - Someone else's token (they share access with you)

## Step 1: Install Node.js

Claude Code needs Node.js (a tool that runs JavaScript programs).

1. Open Git Bash
2. Check if you already have it:

```bash
node --version
```

If you see a version number like `v20.11.0`, skip to Step 2.

If you see "command not found", install it:

**Option A — Download from website:**
1. Go to https://nodejs.org
2. Download the **LTS** version (the one that says "Recommended")
3. Run the installer, click "Next" through everything
4. **Close and reopen Git Bash** (important — it needs to refresh)
5. Check again: `node --version`

**Option B — Using winget (if you have it):**
```bash
winget install OpenJS.NodeJS.LTS
```
Then close and reopen Git Bash.

## Step 2: Install Claude Code

Now the easy part:

```bash
npm install -g @anthropic-ai/claude-code
```

What this does:
- `npm` = Node's package manager (like an app store for terminal tools)
- `install -g` = install globally (available everywhere, not just one folder)
- `@anthropic-ai/claude-code` = the name of the package

Wait for it to finish. You'll see a lot of text scrolling — that's normal.

### Verify it worked

```bash
claude --version
```

You should see something like:

```
2.1.71 (Claude Code)
```

If you see a version number, Claude Code is installed.

## Step 3: First Login

Now you need to connect Claude Code to an account.

### If you have your own Claude account:

```bash
claude
```

It will open a browser window asking you to log in. Sign in with your Claude account. Done.

### If someone gave you a token:

Skip this for now — Chapter 05 covers tokens in detail.

## What just happened?

When you logged in, Claude Code saved a "key card" on your computer (in a file called `.credentials.json`). Next time you run `claude`, it uses that saved card automatically — no need to log in again.

...until the card expires. But we'll deal with that in Chapter 05.

## Quick test

```bash
claude
```

You should see:

```
Claude Code v2.1.71
Opus 4.6 · Claude AI
```

Type something like "hello" and press Enter. If the AI responds, you're set.

Type `/exit` to leave.

---

**Next**: [04 - Your First Conversation](./04-your-first-conversation.md) — what can you actually do with this?
