# Week 3 Lab: Parsing Log Files and Chaining Commands

## Objective

Practice using text-processing commands (`grep`, `sort`, `uniq`, `cut`, `wc`, `sed`, `tr`) and connect them with pipes to analyze real-world-style data.

---

## Setup: Create Sample Data

Run the following commands to create sample files for this lab.

### Create a log file

```bash
$ cd ~
$ mkdir -p lab03 && cd lab03

$ cat > server.log << 'EOF'
2026-02-20 08:01:12 INFO  Server started on port 3000
2026-02-20 08:05:33 INFO  User alice logged in
2026-02-20 08:12:45 WARNING  Disk usage at 85%
2026-02-20 08:15:00 INFO  User bob logged in
2026-02-20 08:22:18 ERROR  Database connection timeout
2026-02-20 08:23:01 ERROR  Database connection timeout
2026-02-20 08:30:55 INFO  User alice logged out
2026-02-20 08:45:12 WARNING  Memory usage at 90%
2026-02-20 09:00:00 INFO  Scheduled backup started
2026-02-20 09:05:33 ERROR  Backup failed: disk full
2026-02-20 09:10:22 INFO  User charlie logged in
2026-02-20 09:15:44 WARNING  Disk usage at 92%
2026-02-20 09:20:00 INFO  User bob logged out
2026-02-20 09:30:11 ERROR  Connection refused on port 5432
2026-02-20 09:35:00 INFO  Admin cleared disk space
2026-02-20 09:40:22 INFO  Scheduled backup started
2026-02-20 09:45:00 INFO  Backup completed successfully
2026-02-20 10:00:00 INFO  User dave logged in
2026-02-20 10:15:33 ERROR  Null pointer exception in /api/users
2026-02-20 10:30:00 INFO  Server health check: OK
EOF
```

### Create a CSV data file

```bash
$ cat > employees.csv << 'EOF'
id,name,department,salary
1,Alice,Engineering,95000
2,Bob,Marketing,72000
3,Charlie,Engineering,88000
4,Dave,Sales,68000
5,Eve,Engineering,102000
6,Frank,Marketing,75000
7,Grace,Sales,71000
8,Hank,Engineering,91000
9,Ivy,Marketing,69000
10,Jack,Sales,73000
EOF
```

---

## Exercise 1: Basic `grep`

Search for all error entries in the log:

```bash
$ grep "ERROR" server.log
```

**Expected output:**
```
2026-02-20 08:22:18 ERROR  Database connection timeout
2026-02-20 08:23:01 ERROR  Database connection timeout
2026-02-20 09:05:33 ERROR  Backup failed: disk full
2026-02-20 09:30:11 ERROR  Connection refused on port 5432
2026-02-20 10:15:33 ERROR  Null pointer exception in /api/users
```

Now count the errors:

```bash
$ grep -c "ERROR" server.log
```

**Expected output:**
```
5
```

Show line numbers for warnings:

```bash
$ grep -n "WARNING" server.log
```

**Expected output:**
```
3:2026-02-20 08:12:45 WARNING  Disk usage at 85%
8:2026-02-20 08:45:12 WARNING  Memory usage at 90%
12:2026-02-20 09:15:44 WARNING  Disk usage at 92%
```

---

## Exercise 2: Inverted Matching

Show all lines that are NOT informational (not INFO):

```bash
$ grep -v "INFO" server.log
```

**Expected output:** Only ERROR and WARNING lines.

---

## Exercise 3: Pipe Chains

Find all users who logged in:

```bash
$ grep "logged in" server.log
```

**Expected output:**
```
2026-02-20 08:05:33 INFO  User alice logged in
2026-02-20 08:15:00 INFO  User bob logged in
2026-02-20 09:10:22 INFO  User charlie logged in
2026-02-20 10:00:00 INFO  User dave logged in
```

Now extract just the usernames. Use `cut` or a pipeline:

```bash
$ grep "logged in" server.log | cut -d " " -f 5
```

**Expected output:**
```
alice
bob
charlie
dave
```

Count how many unique users logged in:

```bash
$ grep "logged in" server.log | cut -d " " -f 5 | sort -u | wc -l
```

**Expected output:**
```
4
```

---

## Exercise 4: Sorting and Counting

Count how many entries exist for each log level:

```bash
$ cut -d " " -f 3 server.log | sort | uniq -c | sort -rn
```

**Expected output:**
```
     10 INFO
      5 ERROR
      3 WARNING
```

> **Note:** The exact field position depends on spacing. If your output differs, adjust the field number in `cut -d " " -f N`.

---

## Exercise 5: Working with CSV Data

View the CSV file:

```bash
$ cat employees.csv
```

Extract just the names (second column):

```bash
$ cut -d "," -f 2 employees.csv
```

**Expected output:**
```
name
Alice
Bob
Charlie
Dave
Eve
Frank
Grace
Hank
Ivy
Jack
```

Skip the header and show only employee names:

```bash
$ tail -n +2 employees.csv | cut -d "," -f 2
```

**Expected output:** The 10 names without the header "name".

---

## Exercise 6: Filtering CSV Data

Find all Engineering employees:

```bash
$ grep "Engineering" employees.csv
```

**Expected output:**
```
1,Alice,Engineering,95000
3,Charlie,Engineering,88000
5,Eve,Engineering,102000
8,Hank,Engineering,91000
```

Extract names and salaries of Engineering staff:

```bash
$ grep "Engineering" employees.csv | cut -d "," -f 2,4
```

**Expected output:**
```
Alice,95000
Charlie,88000
Eve,102000
Hank,91000
```

---

## Exercise 7: Sort CSV by Salary

Sort employees by salary (highest first), skipping the header:

```bash
$ tail -n +2 employees.csv | sort -t "," -k 4 -n -r
```

**Expected output:**
```
5,Eve,Engineering,102000
1,Alice,Engineering,95000
8,Hank,Engineering,91000
3,Charlie,Engineering,88000
6,Frank,Marketing,75000
10,Jack,Sales,73000
2,Bob,Marketing,72000
7,Grace,Sales,71000
9,Ivy,Marketing,69000
4,Dave,Sales,68000
```

Show only the top 3 highest-paid employees:

```bash
$ tail -n +2 employees.csv | sort -t "," -k 4 -n -r | head -3
```

**Expected output:**
```
5,Eve,Engineering,102000
1,Alice,Engineering,95000
8,Hank,Engineering,91000
```

---

## Exercise 8: Using `sed`

Replace "ERROR" with "[ERROR]" for readability:

```bash
$ sed 's/ERROR/[ERROR]/g' server.log | grep "\[ERROR\]"
```

**Expected output:** Error lines with `[ERROR]` instead of `ERROR`.

Remove all comment lines from a sample config:

```bash
$ cat > sample.conf << 'EOF'
# Database configuration
host=localhost
port=5432
# Connection pool
pool_size=10
# Timeout in seconds
timeout=30
EOF

$ sed '/^#/d' sample.conf
```

**Expected output:**
```
host=localhost
port=5432
pool_size=10
timeout=30
```

---

## Exercise 9: Redirection

Save the error report to a file:

```bash
$ grep "ERROR" server.log | sort | uniq -c | sort -rn > error_report.txt
$ cat error_report.txt
```

**Expected output:**
```
      2 2026-02-20 08:22:18 ERROR  Database connection timeout
      1 2026-02-20 10:15:33 ERROR  Null pointer exception in /api/users
      1 2026-02-20 09:30:11 ERROR  Connection refused on port 5432
      1 2026-02-20 09:05:33 ERROR  Backup failed: disk full
```

> **Note:** Because the timestamps differ, `uniq` treats each line as unique unless they are identical. The "Database connection timeout" line appears twice with the same error message but at different times — `uniq` counts exact line matches.

---

## Exercise 10: Building a Pipeline

Combine everything into a useful pipeline. Find the department with the most employees:

```bash
$ tail -n +2 employees.csv | cut -d "," -f 3 | sort | uniq -c | sort -rn
```

**Expected output:**
```
      4 Engineering
      3 Marketing
      3 Sales
```

Engineering has the most employees.

---

## Wrap-Up Checklist

After completing this lab, you should be able to:

- [ ] Use `grep` with flags (`-i`, `-n`, `-c`, `-v`, `-r`) to search text
- [ ] Use `cut` to extract columns from delimited data
- [ ] Use `sort` with `-n`, `-r`, `-k`, `-t` for flexible sorting
- [ ] Use `uniq -c` to count duplicates
- [ ] Chain commands with pipes (`|`)
- [ ] Redirect output to files with `>` and `>>`
- [ ] Use `sed` for basic find-and-replace
- [ ] Build multi-step pipelines to analyze data

## Cleanup

```bash
$ cd ~
$ rm -r lab03/
```
