# Network Commands

Some services are not something you log in to. They listen on a **port** and talk to whoever connects. A **server** is the machine; the port picks the service on it (a website is usually on 80, SSH on 22).

## The tools

| Command | What it does |
|---|---|
| `nc HOST PORT` | opens a raw two-way connection |
| `wget URL` | downloads and saves a file |
| `curl URL` | shows the server's response on screen |

Think of `wget` as photocopying a page to keep, and `curl` as someone reading it out to you. To save under a chosen name: `wget -O page.html URL` (capital O) or `curl -o page.html URL` (small o).

## Solutions

Use the host and port given by your own challenge.

### 1. Connect to a service

```bash
nc HOST PORT
```

The service sends the flag. `Ctrl+C` disconnects.

### 2. Netcat quiz

Connect the same way and answer questions about the command, address and port.

**My experiment:** I used two terminals on one computer.

```bash
nc -lvnp 5436        # terminal 1: wait for a call
nc 127.0.0.1 5436    # terminal 2: call this computer
```

`-l` listen, `-v` show what is happening, `-n` use numbers only, `-p` the port. Each line typed in one appeared in the other. The caller also gets a temporary port, picked by Linux. `Ctrl+C` on one side ended both.

### 3. Download and decode

I did not know the web address at first. `ls` showed a `hint.txt` with the address and file name.

```bash
wget ADDRESS/FILENAME
base64 -d FILENAME
```

### 4. Look at the headers

A web server sends a **body** (the page) and **headers** (information about the response). Browsers hide the headers.

```bash
curl -I http://HOST:PORT/flag
```

`-I` shows only headers, `-i` shows headers and body, `-v` shows the whole exchange. The flag was in a header.

## Key takeaways

- A host picks the computer; a port picks the program.
- Check headers, not just the page.
- Only connect to systems you have permission to use.

[← Previous](05-tab-completion.md) | [Path](README.md)
