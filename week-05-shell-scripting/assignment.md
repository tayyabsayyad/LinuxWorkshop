# Week 5 Assignment: Automate a Developer Workflow

## Instructions

Write Bash scripts for each task below. Submit the **script files** along with **sample output** from running each script. Each script must:

- Start with `#!/bin/bash`
- Include comments explaining what the script does
- Handle edge cases (missing arguments, files not found, etc.)
- Be executable (`chmod +x`)

---

## Setup

```bash
$ cd ~
$ mkdir -p assignment05 && cd assignment05
```

---

## Task 1: File Backup Script (20 points)

Write a script called `backup.sh` that:

1. Takes a filename as an argument.
2. Checks if the file exists. If not, prints an error and exits with code 1.
3. Creates a backup copy named `<filename>.backup.<timestamp>` (e.g., `data.txt.backup.20260222_103000`).
4. Prints a success message showing the backup filename.

### Requirements

- Use `date +%Y%m%d_%H%M%S` to generate the timestamp.
- If no argument is provided, print a usage message: `Usage: ./backup.sh <filename>`.

### Example Usage

```bash
$ echo "important data" > data.txt
$ ./backup.sh data.txt
Backup created: data.txt.backup.20260222_103000

$ ./backup.sh nonexistent.txt
Error: 'nonexistent.txt' does not exist.

$ ./backup.sh
Usage: ./backup.sh <filename>
```

---

## Task 2: Directory Report Script (20 points)

Write a script called `dirreport.sh` that:

1. Takes a directory path as an argument (defaults to the current directory if none given).
2. Checks if the path is a valid directory.
3. Prints a report including:
   - Total number of files
   - Total number of directories
   - Number of hidden files (starting with `.`)
   - The 5 largest files (with sizes)
   - The 5 most recently modified files

### Example Usage

```bash
$ ./dirreport.sh /etc
```

**Expected output (approximate):**
```
=== Directory Report: /etc ===

Total files:       142
Total directories: 38
Hidden files:      3

--- 5 Largest Files ---
<output from: find /etc -type f -exec ls -lS {} + | sort -k5 -rn | head -5>

--- 5 Most Recently Modified ---
<output from: find /etc -type f -exec ls -lt {} + | sort -k6,7 | tail -5>

Report complete.
```

### Requirements

- Use `find` with `wc -l` for counting.
- Use `find` with `ls -lS` (sort by size) for largest files.
- Use functions for each section of the report.

---

## Task 3: Batch Rename Script (20 points)

Write a script called `rename.sh` that renames files by replacing a string in their filenames.

### Usage

```bash
$ ./rename.sh <directory> <search> <replace>
```

### Behavior

1. Find all files in the given directory whose names contain `<search>`.
2. For each matching file, rename it by replacing `<search>` with `<replace>`.
3. Print each rename operation: `Renamed: old_name -> new_name`.
4. At the end, print the total count of files renamed.

### Example

```bash
$ mkdir testdir
$ touch testdir/photo_001.jpg testdir/photo_002.jpg testdir/photo_003.jpg
$ ./rename.sh testdir "photo" "image"
Renamed: photo_001.jpg -> image_001.jpg
Renamed: photo_002.jpg -> image_002.jpg
Renamed: photo_003.jpg -> image_003.jpg
Total renamed: 3
```

### Requirements

- Validate that the directory exists.
- If no matching files are found, print a message and exit.
- Do not rename directories, only files.
- Use a loop and `mv` for renaming.

---

## Task 4: Log Analyzer Script (25 points)

Write a script called `loganalyzer.sh` that analyzes a log file and produces a summary.

### Setup — Create a sample log:

```bash
$ cat > sample.log << 'EOF'
2026-02-20 08:01:12 INFO Server started
2026-02-20 08:05:33 INFO User login: alice
2026-02-20 08:12:45 WARNING High memory usage
2026-02-20 08:15:00 ERROR Database timeout
2026-02-20 08:22:18 INFO User login: bob
2026-02-20 08:30:55 ERROR Disk full
2026-02-20 08:45:12 WARNING CPU spike detected
2026-02-20 09:00:00 INFO Backup started
2026-02-20 09:05:33 ERROR Backup failed
2026-02-20 09:10:22 INFO User login: alice
2026-02-20 09:15:44 WARNING Network latency
2026-02-20 09:20:00 INFO User login: charlie
2026-02-20 09:30:11 INFO Server health check OK
2026-02-20 09:35:00 ERROR Connection refused
2026-02-20 09:40:22 INFO User logout: alice
2026-02-20 09:45:00 INFO User login: dave
2026-02-20 10:00:00 WARNING Disk usage 85%
2026-02-20 10:15:33 ERROR Null pointer exception
2026-02-20 10:30:00 INFO Scheduled maintenance
2026-02-20 10:45:00 INFO Server stopped
EOF
```

### Requirements

The script should:

1. Accept a log file as an argument.
2. Validate the file exists.
3. Print a summary report with:
   - Total number of log entries
   - Count of each log level (INFO, WARNING, ERROR)
   - Percentage of errors
   - All unique users who logged in
   - The time range of the log (first and last timestamps)
4. Optionally accept a second argument `--errors-only` that shows only ERROR lines.

### Example Usage

```bash
$ ./loganalyzer.sh sample.log
```

**Expected output:**
```
=== Log Analysis Report ===
File: sample.log

Total entries: 20

Log Levels:
  INFO:    12
  WARNING:  4
  ERROR:    4

Error rate: 20%

Unique users who logged in:
  alice
  bob
  charlie
  dave

Time range:
  First: 2026-02-20 08:01:12
  Last:  2026-02-20 10:45:00

=== End of Report ===
```

```bash
$ ./loganalyzer.sh sample.log --errors-only
```

**Expected output:**
```
=== ERROR Entries ===
2026-02-20 08:15:00 ERROR Database timeout
2026-02-20 08:30:55 ERROR Disk full
2026-02-20 09:05:33 ERROR Backup failed
2026-02-20 09:35:00 ERROR Connection refused
2026-02-20 10:15:33 ERROR Null pointer exception
Total errors: 5
```

### Hints

- Use `grep -c` for counting.
- Use `grep "User login" | cut/sed/awk` to extract usernames.
- Use `head -1` and `tail -1` to get the first and last lines.
- Use arithmetic `$(( ))` for percentage calculation.

---

## Task 5: Script Quality (15 points)

Review **all** your scripts from Tasks 1-4 and ensure they meet these quality standards:

1. **Error handling:** Every script validates its arguments and prints a usage message if called incorrectly.
2. **Comments:** Each script has a header comment explaining what it does, and complex sections have inline comments.
3. **Clean output:** Output is well-formatted with headers and alignment.
4. **Exit codes:** Scripts exit with `0` on success and `1` on error.
5. **Quoting:** All variables are properly quoted (`"$var"` not `$var`).

For this task, add the following header to each script (just below the shebang):

```bash
# Script: <name>.sh
# Purpose: <one-line description>
# Usage: ./<name>.sh <arguments>
# Author: <your name>
# Date: <date>
```

---

## Rubric

| Criteria | Points |
|----------|--------|
| backup.sh works correctly | 20 |
| dirreport.sh works correctly | 20 |
| rename.sh works correctly | 20 |
| loganalyzer.sh works correctly | 25 |
| Script quality (comments, error handling, quoting) | 15 |
| **Total** | **100** |

### Grading Notes

- Full credit: script works correctly, handles errors, and is well-commented.
- Partial credit: script works but is missing error handling or comments.
- Minimal credit: script has the right idea but does not run.

## Submission

Submit the following files:
- `backup.sh`
- `dirreport.sh`
- `rename.sh`
- `loganalyzer.sh`
- `week05_output.txt` — Terminal output showing each script being run with sample data.

## Cleanup

```bash
$ cd ~
$ rm -r assignment05/
```
