# Week 1: Introduction to Linux & the Terminal

## What is Linux?

Linux is an **open-source operating system kernel** created by Linus Torvalds in 1991. When people say "Linux" they usually mean a complete operating system (called a **distribution** or **distro**) built around the Linux kernel. Popular distros include Ubuntu, Fedora, Debian, and Arch Linux.

### Why Developers Use Linux

- **Servers** — Over 90% of the world's servers run Linux. If you deploy a web app, it almost certainly runs on Linux.
- **Containers** — Docker and Kubernetes are Linux-native technologies.
- **Development tools** — Compilers, interpreters, package managers, and version control systems all work seamlessly on Linux.
- **Automation** — The Linux shell makes it easy to script repetitive tasks.
- **Free and open source** — No license costs, full transparency, massive community.

## The Terminal and the Shell

The **terminal** (also called a terminal emulator) is the window where you type commands.

The **shell** is the program that reads your commands and executes them. The most common shell is **Bash** (Bourne Again Shell). When you open a terminal, you are talking to the shell.

```
You  →  Terminal (window)  →  Shell (Bash)  →  Linux Kernel  →  Hardware
```

### The Prompt

When the shell is ready for input, it displays a **prompt**. A typical prompt looks like:

```
user@hostname:~$
```

| Part | Meaning |
|------|---------|
| `user` | Your username |
| `hostname` | The name of the machine |
| `~` | Your current directory (`~` means your home directory) |
| `$` | You are a regular user (`#` means root/admin) |

## Your First Commands

### `echo` — Print text

```bash
$ echo "Hello, Linux!"
Hello, Linux!
```

### `whoami` — Show your username

```bash
$ whoami
user
```

### `hostname` — Show the machine name

```bash
$ hostname
jslinux
```

### `date` — Show the current date and time

```bash
$ date
Sat Feb 22 10:30:00 UTC 2026
```

### `cal` — Show a calendar

```bash
$ cal
   February 2026
Su Mo Tu We Th Fr Sa
 1  2  3  4  5  6  7
 8  9 10 11 12 13 14
15 16 17 18 19 20 21
22 23 24 25 26 27 28
```

### `clear` — Clear the terminal screen

```bash
$ clear
```

## Navigating the Filesystem

Linux organizes everything in a **tree structure** starting from the **root directory** `/`.

```
/
├── home/          # User home directories
│   └── user/      # Your files live here (~)
├── etc/           # System configuration files
├── var/           # Variable data (logs, databases)
├── tmp/           # Temporary files
├── usr/           # User programs and utilities
├── bin/           # Essential command binaries
└── dev/           # Device files
```

### `pwd` — Print Working Directory

Shows where you currently are in the filesystem.

```bash
$ pwd
/home/user
```

### `ls` — List directory contents

```bash
$ ls
Desktop  Documents  Downloads
```

Common flags:

| Flag | Effect | Example |
|------|--------|---------|
| `-l` | Long format (permissions, size, date) | `ls -l` |
| `-a` | Show hidden files (names starting with `.`) | `ls -a` |
| `-h` | Human-readable file sizes | `ls -lh` |
| `-la` | Combine long format + hidden files | `ls -la` |

```bash
$ ls -la
total 12
drwxr-xr-x  3 user user 4096 Feb 22 10:00 .
drwxr-xr-x  4 root root 4096 Feb 22 09:00 ..
-rw-r--r--  1 user user  220 Feb 22 09:00 .bashrc
drwxr-xr-x  2 user user 4096 Feb 22 10:00 Documents
```

### `cd` — Change Directory

```bash
$ cd Documents       # Move into Documents
$ pwd
/home/user/Documents

$ cd ..              # Move up one level
$ pwd
/home/user

$ cd /               # Move to the root directory
$ pwd
/

$ cd ~               # Move to your home directory (or just: cd)
$ pwd
/home/user
```

**Path types:**

| Type | Starts with | Example | Meaning |
|------|-------------|---------|---------|
| Absolute | `/` | `/home/user/Documents` | Full path from root |
| Relative | anything else | `Documents` or `./Documents` | Path from current directory |
| `..` | | `../other_user` | Parent directory |
| `~` | `~` | `~/Documents` | Home directory shortcut |

## Getting Help

### `man` — Manual pages

```bash
$ man ls
```

This opens the manual for `ls`. Use arrow keys to scroll, press `q` to quit.

### `--help` flag

Most commands support a `--help` flag for a quick summary:

```bash
$ ls --help
```

### `type` — Find out what a command is

```bash
$ type echo
echo is a shell builtin

$ type ls
ls is /bin/ls
```

## Command Reference

| Command | Purpose | Example |
|---------|---------|---------|
| `echo` | Print text to the terminal | `echo "hi"` |
| `whoami` | Show current username | `whoami` |
| `hostname` | Show machine name | `hostname` |
| `date` | Show date and time | `date` |
| `cal` | Show calendar | `cal` |
| `clear` | Clear the screen | `clear` |
| `pwd` | Print working directory | `pwd` |
| `ls` | List directory contents | `ls -la` |
| `cd` | Change directory | `cd /home` |
| `man` | Open manual page | `man ls` |
| `type` | Identify a command | `type echo` |
| `history` | Show command history | `history` |

## Tips

- Press **Tab** to auto-complete file and directory names. This saves time and avoids typos.
- Press the **Up arrow** to cycle through previous commands.
- **Ctrl+C** cancels a running command.
- **Ctrl+L** clears the screen (same as `clear`).
- Linux is **case-sensitive**: `Documents` and `documents` are different names.
