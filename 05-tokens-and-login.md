# 05 — Tokens and Login

## The hotel key card analogy

Imagine Claude Code is a hotel room. To get in, you need a key card.

There are **two types** of key cards:

### Type 1: Guest card (OAuth token)

- You get this by logging in at the front desk (`/login` or `claude auth login`)
- It's saved in a drawer in your room (a file called `.credentials.json`)
- **It expires** — usually after a day or two
- When it expires, you need to go back to the front desk

This is what happens when you run `claude` and log in through the browser.

**Token looks like**: `sk-ant-oat01-...` (the `oat` stands for OAuth)

### Type 2: VIP card (API key)

- Someone creates this from the Anthropic Console (the admin dashboard)
- It **never expires** (unless manually revoked)
- It costs money per use (pay-as-you-go) instead of a monthly subscription
- You store it yourself and pass it to Claude Code

**Token looks like**: `sk-ant-api03-...` (the `api` stands for API)

## Which one do I have?

Look at the beginning of your token:

| Starts with | Type | Expires? | Billing |
|-------------|------|----------|---------|
| `sk-ant-oat01-` | OAuth (guest card) | Yes, every ~48 hours | Monthly subscription |
| `sk-ant-api03-` | API key (VIP card) | No (until revoked) | Pay per use |

## Where does Claude Code keep the key card?

When you log in through the browser, Claude Code saves your token in:

```
~/.claude/.credentials.json
```

This is the "drawer" — Claude Code checks here first every time you start it.

## The expired key card problem

Here's the #1 issue people hit:

1. You logged in last week — key card saved in the drawer
2. The key card expired
3. You try to start Claude Code
4. It checks the drawer, finds the expired card, and says: **"Your account does not have access. Please run /login."**
5. It never checks your pocket (env var token) because it already found a card in the drawer — even though it's expired

**The fix**: Remove the expired card from the drawer.

```bash
rm ~/.claude/.credentials.json
```

This forces Claude Code to look elsewhere for a valid card.

## Using someone else's token

If someone shares their token with you (like a friend sharing their Netflix), you pass it as an **environment variable** — a temporary setting that lasts for one command:

```bash
CLAUDE_CODE_OAUTH_TOKEN=sk-ant-oat01-THEIR-TOKEN-HERE claude
```

What this does:
- `CLAUDE_CODE_OAUTH_TOKEN=...` — "use this key card"
- `claude` — "now open the door"

The token is only active for that one command. When you close the terminal, it's gone.

### But what about the drawer problem?

If there's an expired card in the drawer (`.credentials.json`), Claude Code checks that first and fails — even though you gave it a valid card in your hand.

**Solution**: Delete the drawer card first:

```bash
rm -f ~/.claude/.credentials.json
CLAUDE_CODE_OAUTH_TOKEN=sk-ant-oat01-THEIR-TOKEN-HERE claude
```

Or better — set up an alias (next chapter) that does this automatically.

## Checking your login status

```bash
claude auth status
```

This shows who you're logged in as and whether the token is valid.

## Logging out

```bash
claude auth logout
```

This removes the saved key card. Next time you run `claude`, it'll ask you to log in again.

## Summary

| Situation | What to do |
|-----------|-----------|
| First time setup | Run `claude`, log in through browser |
| "Please run /login" error | Delete `~/.claude/.credentials.json`, try again |
| Using someone's shared token | Pass it as `CLAUDE_CODE_OAUTH_TOKEN=...` |
| Token keeps expiring | Set up an alias (next chapter) |
| Want to start fresh | Run `claude auth logout` |

---

**Next**: [06 - Aliases and Shortcuts](./06-aliases-and-shortcuts.md) — never type that long token again
