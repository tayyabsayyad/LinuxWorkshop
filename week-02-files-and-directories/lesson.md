# Week 2: Files and Directories

## Overview

This week you will learn how to create, copy, move, rename, and delete files and directories. These are the fundamental **CRUD operations** (Create, Read, Update, Delete) of the Linux filesystem. You will also learn about wildcards and how to find files.

## Creating Files and Directories

### `mkdir` — Make directories

```bash
$ mkdir projects
$ mkdir -p projects/webapp/src    # -p creates parent directories as needed
```

| Flag | Effect |
|------|--------|
| `-p` | Create parent directories if they do not exist |
| `-v` | Print a message for each created directory |

### `touch` — Create empty files (or update timestamps)

```bash
$ touch README.md
$ touch file1.txt file2.txt file3.txt    # Create multiple files at once
```

If the file already exists, `touch` updates its modification timestamp without changing its contents.

### Creating files with content

You can redirect output into a file using `>` and `>>`:

```bash
$ echo "Hello World" > greeting.txt      # Create file (overwrites if exists)
$ echo "Another line" >> greeting.txt    # Append to file
```

> **Warning:** `>` **overwrites** the file. `>>` **appends** to it. Be careful with `>` on important files.

---

## Reading Files

### `cat` — Display file contents

```bash
$ cat greeting.txt
Hello World
Another line
```

### `less` — View files page by page

```bash
$ less /etc/passwd
```

Use arrow keys to scroll, `/` to search, `q` to quit.

### `head` and `tail` — View the beginning or end of a file

```bash
$ head -5 /etc/passwd     # First 5 lines
$ tail -5 /etc/passwd     # Last 5 lines
```

### `wc` — Word count

```bash
$ wc greeting.txt
 2  4 26 greeting.txt
```

Output: lines, words, characters.

| Flag | Counts |
|------|--------|
| `-l` | Lines only |
| `-w` | Words only |
| `-c` | Characters/bytes only |

---

## Copying, Moving, and Renaming

### `cp` — Copy files and directories

```bash
$ cp greeting.txt backup.txt              # Copy a file
$ cp greeting.txt projects/               # Copy into a directory
$ cp -r projects/ projects_backup/        # Copy a directory recursively
```

| Flag | Effect |
|------|--------|
| `-r` | Recursive (required for directories) |
| `-v` | Verbose — show what is being copied |
| `-i` | Interactive — ask before overwriting |

### `mv` — Move or rename files

```bash
$ mv backup.txt archive.txt              # Rename a file
$ mv archive.txt projects/               # Move file into a directory
$ mv projects/old_name/ projects/new_name/  # Rename a directory
```

> **Key insight:** In Linux, renaming and moving are the same operation. `mv` changes a file's path.

---

## Deleting Files and Directories

### `rm` — Remove files

```bash
$ rm archive.txt                # Delete a file
$ rm -i important.txt           # Ask for confirmation first
$ rm file1.txt file2.txt        # Delete multiple files
```

### `rm -r` — Remove directories

```bash
$ rm -r projects_backup/        # Delete a directory and everything inside it
```

### `rmdir` — Remove empty directories only

```bash
$ rmdir empty_folder/           # Fails if directory is not empty
```

> **Warning:** `rm` does not have a recycle bin. Deleted files are gone permanently. Always double-check before running `rm -r`.

---

## Wildcards (Globbing)

Wildcards let you match multiple files at once.

| Wildcard | Matches | Example |
|----------|---------|---------|
| `*` | Any number of characters | `*.txt` matches all `.txt` files |
| `?` | Exactly one character | `file?.txt` matches `file1.txt`, `fileA.txt` |
| `[abc]` | One character from the set | `file[123].txt` matches `file1.txt`, `file2.txt`, `file3.txt` |
| `[a-z]` | One character in the range | `file[a-c].txt` matches `filea.txt`, `fileb.txt`, `filec.txt` |

### Examples

```bash
$ ls *.txt                  # List all .txt files
$ cp *.md docs/             # Copy all markdown files into docs/
$ rm temp_*                 # Delete all files starting with "temp_"
$ ls file[1-3].txt          # List file1.txt, file2.txt, file3.txt
```

---

## Finding Files

### `find` — Search for files by name, type, or other criteria

```bash
$ find . -name "*.txt"                   # Find all .txt files in current directory tree
$ find /home -name "README.md"           # Find README.md anywhere under /home
$ find . -type d                         # Find only directories
$ find . -type f -name "*.log"           # Find only files ending in .log
```

| Option | Meaning |
|--------|---------|
| `-name "pattern"` | Match filename (case-sensitive) |
| `-iname "pattern"` | Match filename (case-insensitive) |
| `-type f` | Files only |
| `-type d` | Directories only |
| `.` | Start searching from the current directory |

### `which` — Find where a command is located

```bash
$ which python
/usr/bin/python

$ which ls
/bin/ls
```

---

## File Types

### `file` — Determine file type

```bash
$ file greeting.txt
greeting.txt: ASCII text

$ file /bin/ls
/bin/ls: ELF 64-bit LSB executable
```

Linux does **not** rely on file extensions to determine type. A file named `photo.txt` could contain anything. The `file` command inspects the actual content.

---

## Viewing Directory Trees

### `tree` — Display directory structure

```bash
$ tree projects/
projects/
├── webapp/
│   └── src/
└── README.md
```

> **Note:** `tree` may not be installed on all systems. If not available, you can use `find . -type f` or `ls -R` as alternatives.

---

## Command Reference

| Command | Purpose | Example |
|---------|---------|---------|
| `mkdir` | Create directories | `mkdir -p src/components` |
| `touch` | Create empty files | `touch index.html` |
| `cat` | Display file contents | `cat README.md` |
| `less` | View file page by page | `less longfile.txt` |
| `head` | View first N lines | `head -10 file.txt` |
| `tail` | View last N lines | `tail -10 file.txt` |
| `wc` | Count lines/words/characters | `wc -l file.txt` |
| `cp` | Copy files/directories | `cp -r src/ backup/` |
| `mv` | Move or rename | `mv old.txt new.txt` |
| `rm` | Delete files/directories | `rm -r old_folder/` |
| `rmdir` | Delete empty directories | `rmdir empty/` |
| `find` | Search for files | `find . -name "*.js"` |
| `file` | Identify file type | `file mystery.dat` |
| `which` | Find command location | `which node` |
| `tree` | Show directory tree | `tree -L 2` |

## Tips

- Use `mkdir -p` to avoid errors when creating nested directories.
- Use `cp -i` and `mv -i` when working with important files to get a confirmation prompt.
- Combine `find` with other commands to perform powerful batch operations (you will learn this in Week 3).
- Use `ls -R` to recursively list a directory if `tree` is not installed.
