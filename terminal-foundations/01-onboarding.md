# Basic CTF Onboarding

## What is a flag?

A flag is a piece of text that proves you solved a challenge. It has a fixed format with curly braces and often swaps letters for numbers, so copy it instead of typing it.

**Practised:** finding flags by following instructions, opening a website and downloading a file.

## The webshell

A real Linux terminal inside the browser, so nothing needs installing. The line ending in `$` is the **prompt**: the computer is ready for a command.

After login, many systems show a **Message of the Day**, a short note from the administrator. One challenge used it.

## Connecting with SSH

```bash
ssh -p PORT user@host
```

| Part | Meaning |
|---|---|
| `ssh` | the program |
| `-p PORT` | which port to connect to |
| `user` | who you log in as |
| `host` | the remote machine |

## Key takeaways

- Flags are exact, so copy and paste them.
- SSH lets you use another computer's terminal from your own.

[← Path](README.md) | [Next →](02-basic-commands.md)
