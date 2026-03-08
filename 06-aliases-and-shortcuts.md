# 06 — Aliases and Shortcuts

## The problem

Every time you want to use someone's shared token, you have to type:

```bash
rm -f ~/.claude/.credentials.json
CLAUDE_CODE_OAUTH_TOKEN=sk-ant-oat01-a-very-long-token-that-nobody-wants-to-type-every-time claude
```

That's annoying. Let's fix it.

## What is an alias?

An alias is a nickname for a long command. Instead of typing the whole thing, you type one word.

Real-world analogy: Instead of saying "Can I have a grande iced oat milk latte with an extra shot?", you tell the barista "the usual."

## Creating an alias

### Step 1: Open your `.bashrc` file

Your `.bashrc` is a settings file that runs every time you open Git Bash. It's where you put your shortcuts.

```bash
notepad ~/.bashrc
```

This opens the file in Notepad. If the file doesn't exist, Notepad will ask to create it — say yes.

### Step 2: Add your alias

Add this line (replace the token with your actual token):

```bash
alias myname='rm -f ~/.claude/.credentials.json 2>/dev/null; CLAUDE_CODE_OAUTH_TOKEN=sk-ant-oat01-YOUR-TOKEN-HERE claude'
```

Let's break this down:

| Part | What it does |
|------|-------------|
| `alias myname=` | "When I type `myname`, do everything inside the quotes" |
| `rm -f ~/.claude/.credentials.json 2>/dev/null;` | Delete any expired key card from the drawer (silently, no error if it doesn't exist) |
| `CLAUDE_CODE_OAUTH_TOKEN=sk-ant-oat01-...` | Use this token |
| `claude` | Start Claude Code |

The `2>/dev/null` part just means "don't show error messages if the file doesn't exist." It keeps things clean.

### Step 3: Save and reload

1. Save the file in Notepad (Ctrl+S)
2. Close Notepad
3. Back in Git Bash, reload your settings:

```bash
source ~/.bashrc
```

### Step 4: Use it

```bash
myname
```

That's it. Claude Code starts with your token, no expired cards in the way.

## Adding more options

### Continue last conversation

```bash
myname --continue
```

The alias just replaces the `claude` part — you can still add flags after it.

### Dangerous mode (skip permission prompts)

```bash
alias myname='rm -f ~/.claude/.credentials.json 2>/dev/null; CLAUDE_CODE_OAUTH_TOKEN=sk-ant-oat01-YOUR-TOKEN-HERE claude --dangerously-skip-permissions'
```

This skips the "Allow? (y/n)" prompts. Only use this if you trust Claude and don't want to approve every action.

## Multiple aliases

You can have more than one alias. For example, if you have access to two different accounts:

```bash
alias claude-work='rm -f ~/.claude/.credentials.json 2>/dev/null; CLAUDE_CODE_OAUTH_TOKEN=sk-ant-oat01-WORK-TOKEN claude'
alias claude-personal='rm -f ~/.claude/.credentials.json 2>/dev/null; CLAUDE_CODE_OAUTH_TOKEN=sk-ant-oat01-PERSONAL-TOKEN claude'
```

Now `claude-work` uses one account, `claude-personal` uses another.

## Checking your aliases

To see all your aliases:

```bash
alias
```

To see a specific one:

```bash
alias myname
```

## Removing an alias

Edit `~/.bashrc` in Notepad and delete the line. Then:

```bash
source ~/.bashrc
```

## Security note

Your token is stored in plain text in `~/.bashrc`. This is fine for a personal computer. But:

- Don't share your `.bashrc` file with anyone
- Don't paste it in screenshots (blur or cover the token)
- If you think someone saw your token, ask the token owner to revoke it and get a new one

### Extra security (optional)

Store the token in a separate hidden file instead of directly in the alias:

```bash
# One-time setup: save token to a file
echo "sk-ant-oat01-YOUR-TOKEN-HERE" > ~/.claude/.my-token
```

Then use this alias:

```bash
alias myname='rm -f ~/.claude/.credentials.json 2>/dev/null; CLAUDE_CODE_OAUTH_TOKEN=$(cat ~/.claude/.my-token) claude'
```

Now the token isn't visible in your `.bashrc` — it's read from a separate file each time.

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| `command not found: myname` | Alias not loaded | Run `source ~/.bashrc` |
| Still getting "Please run /login" | Token expired or invalid | Get a new token from the owner |
| Alias works but wrong account | Wrong token in alias | Check `claude auth status` after starting |
| Changes to `.bashrc` don't take effect | Need to reload | Run `source ~/.bashrc` or open a new terminal |

---

**Next**: [07 - Common Problems](./07-common-problems.md) — quick fixes for things that go wrong
