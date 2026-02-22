# Week 3: Text Processing & Pipelines

## Overview

Linux provides a powerful set of tools for working with text. Since configuration files, logs, data files, and source code are all plain text, knowing how to search, filter, sort, and transform text from the command line is one of the most valuable skills a developer can have.

This week you will learn text-processing commands and how to connect them together using **pipes** and **redirection**.

## Viewing Text Files (Review)

These commands were introduced in Week 2. Here is a quick reference:

| Command | Purpose | Example |
|---------|---------|---------|
| `cat` | Print entire file | `cat file.txt` |
| `less` | View file page by page | `less file.txt` |
| `head -n N` | First N lines | `head -n 5 file.txt` |
| `tail -n N` | Last N lines | `tail -n 5 file.txt` |

### `tail -f` — Follow a file in real time

```bash
$ tail -f /var/log/syslog
```

This is commonly used to watch log files as new entries are added. Press **Ctrl+C** to stop.

---

## Searching Text with `grep`

`grep` searches for lines that match a pattern.

```bash
$ grep "error" logfile.txt
```

This prints every line in `logfile.txt` that contains the word "error".

### Common `grep` Flags

| Flag | Effect | Example |
|------|--------|---------|
| `-i` | Case-insensitive search | `grep -i "error" log.txt` |
| `-n` | Show line numbers | `grep -n "error" log.txt` |
| `-c` | Count matching lines | `grep -c "error" log.txt` |
| `-v` | Invert match (lines that do NOT match) | `grep -v "debug" log.txt` |
| `-r` | Search recursively in directories | `grep -r "TODO" src/` |
| `-l` | Show only filenames with matches | `grep -rl "TODO" src/` |
| `-w` | Match whole words only | `grep -w "error" log.txt` |

### Examples

```bash
$ grep -i "warning" server.log       # Find warnings (case-insensitive)
$ grep -n "function" app.js          # Show line numbers of function definitions
$ grep -c "404" access.log           # Count how many 404 errors
$ grep -v "^#" config.txt            # Show lines that are not comments
$ grep -r "import" src/              # Find all import statements in src/
```

### Basic Regular Expressions with `grep`

| Pattern | Meaning | Example |
|---------|---------|---------|
| `^` | Start of line | `grep "^Error" log.txt` |
| `$` | End of line | `grep "done$" log.txt` |
| `.` | Any single character | `grep "v.r" file.txt` matches "var", "ver" |
| `*` | Zero or more of previous character | `grep "go*d" file.txt` |
| `[abc]` | Character class | `grep "[0-9]" file.txt` |

---

## Counting with `wc`

```bash
$ wc file.txt
  42  310 2048 file.txt
```

Output: lines, words, bytes.

| Flag | Counts |
|------|--------|
| `-l` | Lines only |
| `-w` | Words only |
| `-c` | Bytes only |

```bash
$ wc -l *.txt             # Count lines in all .txt files
$ wc -w essay.txt         # Count words
```

---

## Sorting with `sort`

```bash
$ sort names.txt           # Sort lines alphabetically
$ sort -r names.txt        # Reverse sort
$ sort -n numbers.txt      # Sort numerically
$ sort -u names.txt        # Sort and remove duplicates
```

| Flag | Effect |
|------|--------|
| `-r` | Reverse order |
| `-n` | Numeric sort (instead of alphabetical) |
| `-u` | Remove duplicate lines |
| `-k N` | Sort by the Nth field/column |
| `-t ","` | Set field delimiter (default is whitespace) |

### Example: Sort a CSV by the third column

```bash
$ sort -t "," -k 3 -n data.csv
```

---

## Removing Duplicates with `uniq`

`uniq` removes **adjacent** duplicate lines. It is almost always used with `sort` first.

```bash
$ sort names.txt | uniq            # Remove duplicates
$ sort names.txt | uniq -c         # Count occurrences of each line
$ sort names.txt | uniq -d         # Show only duplicated lines
```

---

## Cutting Columns with `cut`

`cut` extracts specific columns from text.

```bash
$ cut -d "," -f 1 data.csv          # First column of a CSV
$ cut -d "," -f 1,3 data.csv        # First and third columns
$ cut -d ":" -f 1 /etc/passwd       # Usernames from /etc/passwd
```

| Flag | Effect |
|------|--------|
| `-d` | Set field delimiter |
| `-f N` | Select field(s) N |
| `-c N-M` | Select character positions N through M |

---

## Stream Editing with `sed`

`sed` performs text transformations. The most common use is find-and-replace.

```bash
$ sed 's/old/new/' file.txt         # Replace first occurrence per line
$ sed 's/old/new/g' file.txt        # Replace all occurrences (global)
$ sed -i 's/old/new/g' file.txt     # Edit the file in place
```

### Examples

```bash
$ sed 's/http/https/g' urls.txt            # Upgrade http to https
$ sed '/^#/d' config.txt                   # Delete comment lines
$ sed -n '5,10p' file.txt                  # Print only lines 5-10
```

---

## Pipes — Connecting Commands

The **pipe** operator `|` sends the output of one command as input to the next command.

```bash
$ command1 | command2 | command3
```

### Examples

```bash
$ cat access.log | grep "404"                # Find 404 errors in a log
$ cat access.log | grep "404" | wc -l        # Count 404 errors
$ ls -l | sort -k 5 -n -r | head -5         # 5 largest files in directory
$ cat names.txt | sort | uniq               # Sorted unique names
$ history | grep "git"                       # Find git commands in history
```

### Practical pipeline: Top 10 most common words

```bash
$ cat essay.txt | tr ' ' '\n' | sort | uniq -c | sort -rn | head -10
```

Breaking it down:

| Step | Command | Effect |
|------|---------|--------|
| 1 | `cat essay.txt` | Read the file |
| 2 | `tr ' ' '\n'` | Replace spaces with newlines (one word per line) |
| 3 | `sort` | Sort words alphabetically |
| 4 | `uniq -c` | Count adjacent duplicates |
| 5 | `sort -rn` | Sort by count, descending |
| 6 | `head -10` | Show top 10 |

---

## Redirection

Redirection sends command output to files instead of the screen.

| Operator | Effect | Example |
|----------|--------|---------|
| `>` | Write output to file (overwrite) | `echo "hi" > file.txt` |
| `>>` | Append output to file | `echo "bye" >> file.txt` |
| `<` | Read input from file | `sort < names.txt` |
| `2>` | Redirect error messages to file | `find / -name "x" 2> errors.txt` |
| `2>/dev/null` | Discard error messages | `find / -name "x" 2>/dev/null` |
| `&>` | Redirect both output and errors | `command &> all_output.txt` |

### Combining pipes and redirection

```bash
$ grep "ERROR" server.log | sort | uniq -c | sort -rn > error_report.txt
```

This searches for errors, counts unique messages, sorts by frequency, and saves the result to a file.

---

## The `tr` Command — Translate Characters

```bash
$ echo "HELLO" | tr 'A-Z' 'a-z'       # Convert to lowercase
hello

$ echo "hello world" | tr ' ' '_'     # Replace spaces with underscores
hello_world

$ echo "aabbcc" | tr -d 'b'           # Delete all 'b' characters
aacc

$ echo "aabbcc" | tr -s 'a'           # Squeeze repeated 'a' to one
abcc
```

---

## Command Reference

| Command | Purpose | Example |
|---------|---------|---------|
| `grep` | Search for patterns in text | `grep -rn "TODO" src/` |
| `wc` | Count lines, words, characters | `wc -l file.txt` |
| `sort` | Sort lines | `sort -n data.txt` |
| `uniq` | Remove adjacent duplicates | `sort data.txt \| uniq -c` |
| `cut` | Extract columns | `cut -d "," -f 1 data.csv` |
| `sed` | Stream editor (find/replace) | `sed 's/old/new/g' file.txt` |
| `tr` | Translate/delete characters | `echo "HI" \| tr 'A-Z' 'a-z'` |
| `\|` | Pipe output to next command | `cat log \| grep error` |
| `>` | Redirect output to file | `echo "hi" > file.txt` |
| `>>` | Append output to file | `echo "bye" >> file.txt` |

## Tips

- Think of pipes as an assembly line: each command does one small job and passes the result forward.
- When building a pipeline, start with one command and add stages one at a time. Test after each addition.
- `grep -r` is your best friend for searching through project source code.
- Use `2>/dev/null` to suppress error messages when you only care about successful results.
