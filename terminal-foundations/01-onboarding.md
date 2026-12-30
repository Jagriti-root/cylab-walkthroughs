# Basic CTF Onboarding

## What is a flag?

A piece of text that proves you solved a challenge. It has a fixed format with curly braces and often swaps letters for numbers, so copy it instead of typing it.

## Solutions

### Finding your first flags (3 challenges)

1. Read the challenge instructions.
2. Get the flag the way they describe: copy it, open a website, or download a file.
3. Submit the whole flag, including the braces.

### Meet the webshell

1. Open the webshell, a Linux terminal in the browser.
2. Log in with your account.
3. Read the **Message of the Day** printed after login. The flag is there.

### Connecting with SSH

1. Copy the port, username and host from the challenge.
2. Run:

```bash
ssh -p PORT ctf-player@HOST
```

3. Enter the password given in the challenge. Nothing shows while you type.
4. The flag appears on the remote machine.

## Key takeaways

- Flags are exact, so copy and paste them.
- `-p` sets the port in `ssh`.

[← Path](README.md) | [Next →](02-basic-commands.md)
