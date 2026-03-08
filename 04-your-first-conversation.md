# 04 — Your First Conversation

## Starting Claude Code

Open Git Bash and type:

```bash
claude
```

You'll see a welcome screen with the model name and your project path. Now you're in a conversation.

## How it works

It's like texting. You type a message, press Enter, and Claude responds.

```
> What time is it?

It's 2:35 AM SEAST (Monday 09 March 2026).
```

But unlike a chatbot on a website, Claude Code can **do things on your computer**:
- Read and edit files
- Create folders and projects
- Run commands
- Search the internet
- Manage your git history

## Permission prompts

When Claude wants to do something on your computer, it asks first:

```
Claude wants to run: ls ~/Documents

Allow? (y/n)
```

- Press **y** to allow
- Press **n** to deny

This is a safety feature. Claude won't silently delete your files or run dangerous commands without asking.

## Useful things to try

### Ask questions
```
> What files are in this folder?
> What does this file do?
> How do I install Python?
```

### Ask it to create things
```
> Create a simple HTML page that says "Hello World"
> Make a folder called "my-project" with a README file
```

### Continue a previous conversation
```bash
claude --continue
```

This picks up where you left off. Very useful — you don't lose context between sessions.

### Resume a specific conversation
```bash
claude --resume
```

Shows a list of past conversations to choose from.

## Slash commands

Inside a conversation, you can type special commands starting with `/`:

| Command | What it does |
|---------|-------------|
| `/help` | Show all available commands |
| `/clear` | Clear the conversation (start fresh) |
| `/exit` | Leave Claude Code |
| `/compact` | Summarize the conversation to save space |

## Tips for good conversations

1. **Be direct** — "Make a file called hello.txt" works better than "Could you perhaps create a file?"
2. **Give context** — "I'm building a website" helps Claude understand what you need
3. **Ask follow-ups** — Claude remembers everything in the current conversation
4. **Don't worry about mistakes** — You can always clarify or say "that's not what I meant"

## When to close and reopen

- The conversation has gone too long and Claude seems confused → `/clear` or restart
- You want to work in a different folder → exit, `cd` to new folder, start again
- Something feels stuck → exit and run `claude --continue` to get a fresh start with context

---

**Next**: [05 - Tokens and Login](./05-tokens-and-login.md) — the "key card" system explained
