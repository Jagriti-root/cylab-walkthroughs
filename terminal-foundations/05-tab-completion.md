# Tab Completion

The **shell** is the program that reads your commands, and it can finish names for you. Type the first letters and press **Tab**. If several names match, press Tab twice to list them, then type a little more.

`cd folder` moves into a directory, and Tab works there too.

## Solutions

1. **One long name:** `ls`, type `cat` and the first two letters, press Tab.
2. **Many similar names:** press Tab twice to see the matches, narrow it down and read the right file.
3. **Inside a folder:** `cd` with Tab, then `cat` the file.
4. **The race:** a script builds a long chain of folders that locks after ten seconds.

### Where I got stuck

I tried at least 20 times to type through the folders and could not do it in time. It was frustrating, because it looked basic. I searched for help and found a way to let one command do the work:

```bash
./.race.sh && find track/ -type f -exec cat {} +
```

| Part | Meaning |
|---|---|
| `./.race.sh` | run the hidden script |
| `&&` | continue only if it succeeded |
| `find track/ -type f` | find every file under `track` |
| `-exec cat {} +` | print the files it found |

## Key takeaways

- Tab saves time and prevents typos.
- When speed matters, let a command do the walking.

[← Previous](04-real-commands.md) | [Path](README.md)
