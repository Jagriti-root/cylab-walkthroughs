# Entering Practice Commands

## The basics

A command is the name of a program typed at the prompt, followed by Enter. **Options** change what it does: short ones use one dash (`-h`), long ones use two (`--help`).

`giveflag` is a practice program made for this path. Real Linux systems do not have it.

## Solutions

For each challenge, first connect with `ssh -p PORT ctf-player@HOST` using the details given.

### Flag A: run a command

```bash
giveflag
```

Typing the program's name runs it.

### Flag H: ask for help

```bash
giveflag -h
```

`-h` prints a summary of the command and its options.

### Flag B: a short option

```bash
giveflag -b
```

### Flag S: a long option

```bash
giveflag --show-all
```

## Key takeaways

- The program decides what each option means.
- Try `-h` or `--help` when stuck.

[← Previous](01-onboarding.md) | [Path](README.md) | [Next →](03-less-pager.md)
