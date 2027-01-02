# Common Tools: tar, grep and find

## tar: bundles and archives

`tar` packs many files into one; `gzip` compresses it (`.tar.gz`).

| Option | Meaning |
|---|---|
| `-t` | list contents without extracting |
| `-x` | extract |
| `-z` | gzip-compressed |
| `-v` | show each name |
| `-f` | archive file name follows |

Look first with `tar -tzvf file.tar.gz`, then extract with `tar -xzvf file.tar.gz`.

## grep: search inside files

`grep pattern file` prints matching lines. `-i` ignores case, `-n` shows line numbers, `-c` counts, `-v` inverts, `-r` searches a whole folder and `-l` prints only file names.

## find: locate files

```bash
find . -name "flag.txt"
find / -name "flag.txt" 2>/dev/null
```

`.` means start here and `/` means search everything. `2>/dev/null` hides permission errors. You can combine tests such as `-type f`, `-user`, `-group` and `-size`.

## Solutions

1. **Care package:** download the files into one folder with `wget`, read the instructions with `less`, extract the archive, then `cat flag.txt`.
2. **Needle in a haystack:** download the files and search with `grep -n academy haystack.txt` to see the matching line number.
3. **Thinking in reverse:** when you know what you don't want, `grep -v` removes those lines and leaves the interesting one.
4. **Lost file:** `find ./ -name flag.txt` prints its path. `cd` there and `cat flag.txt`.

## Key takeaways

- `grep` finds text; `find` finds files.
- Inspect an archive before unpacking it.

[← Previous](08-paths.md) | [Path](README.md)
