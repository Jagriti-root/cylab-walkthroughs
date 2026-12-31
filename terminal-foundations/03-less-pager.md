# Reading Long Text with `man` and `less`

`--help` gives a short summary. `man <command>` gives the full manual. Manuals are long, so they open in a **pager** called `less`, which shows one screen at a time. You can also use it on any file: `less filename`.

## Keys inside less

| Key | Action |
|---|---|
| `Space` / `b` | forward / back one page |
| `↓` / `↑` | one line down / up |
| `g` / `G` | start / end of the text |
| `/word` then Enter | search |
| `n` | next match |
| `q` | quit |

## Solutions

Each lesson starts by logging in over SSH.

1. **First manual page:** `man less-lesson-1`, then read it.
2. **Flag further down:** `man less-lesson-2`, moving with `Space`, `b` and the arrows until the end.
3. **Jump to the end:** `man less-lesson-3`, then press `G`.
4. **A very long file:** type `less w`, press Tab to complete `war-and-peace.txt`, open it and press `G`.
5. **Search inside it:** open the same file and type `/academy`, then Enter.

## Key takeaways

- Search instead of scrolling when you know what you want.
- `q` gets you out.

[← Previous](02-basic-commands.md) | [Path](README.md) | [Next →](04-real-commands.md)
