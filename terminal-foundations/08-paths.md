# Directories and Paths

Linux files form one tree. The top is the **root directory**, `/`. A **path** is a location written out, such as `/home/ctf-player`.

- A path starting with `/` is **absolute**: it works from anywhere.
- Any other path is **relative** to where you are now.

| Command | What it does |
|---|---|
| `pwd` | show where you are |
| `cd name` | go into a folder |
| `cd ..` | go up one level |
| `cd /` | go to the top |
| `cd` | go home |
| `ls -la` | list everything, including hidden files |

## Solutions

1. **Next door:** `ls -l`, `cd` into the flag folder, then `ls -la` because the file is hidden.
2. **Above you:** `cd ..`, then `ls`.
3. **The top:** `cd /`, then `ls -la`.
4. **Temporary folder:** `cd /tmp`, then `ls -la`.

Then read the file with `cat`.

## Key takeaway

If a folder looks empty, check for hidden files.

[← Previous](07-terminal-editors.md) | [Path](README.md) | [Next →](09-common-tools.md)
