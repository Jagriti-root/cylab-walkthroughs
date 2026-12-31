# Real Linux Commands

You start in your **home directory**, your own folder on the machine.

## Commands used

- `ls` lists files. `ls -a` includes hidden ones (names starting with a dot); `ls -l` adds size, owner and permissions.
- `cat` prints a file's contents. For long files, use `less`.
- `base64 -d` decodes Base64 text.

## Encoding is not encryption

Base64 only looks scrambled. Anyone can decode it without a key, so it protects nothing.

## Solutions

1. **Read a manual:** `man giveflag`.
2. **List files:** `ls`.
3. **Find the real one:** `ls`, then `cat filename` on the files. A file's name does not guarantee what is inside.
4. **Decode:** `ls`, `cat filename`, spot the Base64 text, then:

```bash
base64 -d filename
```

## Key takeaways

- Look first, then read.
- Learn to recognise Base64; it shows up often in security.

[← Previous](03-less-pager.md) | [Path](README.md) | [Next →](05-tab-completion.md)
