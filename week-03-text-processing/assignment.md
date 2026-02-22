# Week 3 Assignment: Text Processing with Pipes

## Instructions

Complete each task using command-line text processing tools. Record the **command(s)** you used and the **output** for each task. Focus on building efficient pipelines.

---

## Setup

Create the following data files in a new directory before starting.

```bash
$ cd ~
$ mkdir -p assignment03 && cd assignment03
```

### File 1: `access.log`

```bash
$ cat > access.log << 'EOF'
192.168.1.10 - - [20/Feb/2026:08:01:12] "GET /index.html HTTP/1.1" 200 1024
192.168.1.15 - - [20/Feb/2026:08:05:33] "GET /about.html HTTP/1.1" 200 2048
192.168.1.10 - - [20/Feb/2026:08:12:45] "POST /api/login HTTP/1.1" 200 512
192.168.1.22 - - [20/Feb/2026:08:15:00] "GET /index.html HTTP/1.1" 200 1024
192.168.1.15 - - [20/Feb/2026:08:22:18] "GET /products HTTP/1.1" 404 0
192.168.1.33 - - [20/Feb/2026:08:30:55] "GET /api/users HTTP/1.1" 500 0
192.168.1.10 - - [20/Feb/2026:08:45:12] "GET /contact.html HTTP/1.1" 200 1536
192.168.1.22 - - [20/Feb/2026:08:50:00] "POST /api/login HTTP/1.1" 401 0
192.168.1.33 - - [20/Feb/2026:09:00:00] "GET /index.html HTTP/1.1" 200 1024
192.168.1.15 - - [20/Feb/2026:09:05:33] "GET /dashboard HTTP/1.1" 302 0
192.168.1.10 - - [20/Feb/2026:09:10:22] "GET /api/products HTTP/1.1" 200 4096
192.168.1.44 - - [20/Feb/2026:09:15:44] "GET /index.html HTTP/1.1" 200 1024
192.168.1.22 - - [20/Feb/2026:09:20:00] "POST /api/login HTTP/1.1" 200 512
192.168.1.33 - - [20/Feb/2026:09:30:11] "GET /products HTTP/1.1" 404 0
192.168.1.44 - - [20/Feb/2026:09:35:00] "GET /about.html HTTP/1.1" 200 2048
192.168.1.10 - - [20/Feb/2026:09:40:22] "DELETE /api/users/5 HTTP/1.1" 403 0
192.168.1.15 - - [20/Feb/2026:09:45:00] "GET /index.html HTTP/1.1" 200 1024
192.168.1.22 - - [20/Feb/2026:10:00:00] "GET /dashboard HTTP/1.1" 200 3072
192.168.1.33 - - [20/Feb/2026:10:15:33] "GET /api/users HTTP/1.1" 500 0
192.168.1.10 - - [20/Feb/2026:10:30:00] "GET /index.html HTTP/1.1" 200 1024
EOF
```

### File 2: `grades.csv`

```bash
$ cat > grades.csv << 'EOF'
student,course,grade
Alice,Linux,92
Bob,Linux,78
Charlie,Linux,85
Dave,Linux,91
Eve,Linux,88
Alice,Python,95
Bob,Python,82
Charlie,Python,79
Dave,Python,87
Eve,Python,93
Alice,Databases,88
Bob,Databases,75
Charlie,Databases,90
Dave,Databases,84
Eve,Databases,91
EOF
```

---

## Task 1: Log Analysis — HTTP Status Codes (20 points)

Using `access.log`:

1. Count the total number of requests in the log file.
2. Find all requests that returned a **404** status code. List them.
3. Find all requests that returned a **500** status code. List them.
4. Count how many requests returned each status code. (Hint: extract the status code field, then use `sort | uniq -c | sort -rn`.)
5. What was the most common status code?

---

## Task 2: Log Analysis — IP Addresses (20 points)

Using `access.log`:

1. Extract all unique IP addresses from the log. (Hint: the IP is the first field.)
2. Count how many requests each IP address made. Sort by most requests first.
3. Which IP address made the most requests?
4. Find all requests made by `192.168.1.33`. What pages did they visit?

---

## Task 3: Log Analysis — Page Popularity (15 points)

Using `access.log`:

1. Extract the requested URLs (e.g., `/index.html`, `/api/login`). (Hint: you may need to use `cut` or a combination of tools to isolate the URL field.)
2. Count how many times each page was requested. Show the top 5 most visited pages.
3. How many unique pages were requested in total?

---

## Task 4: Grade Analysis (20 points)

Using `grades.csv`:

1. List all students who scored **90 or above** in any course. Show the full line. (Hint: think about how to match numbers 90-99 and 100 with `grep`.)
2. Calculate the number of grades recorded for each course. (Hint: extract the course column, skip the header, then count.)
3. Sort all Linux grades from highest to lowest. Show only the student name and grade.
4. Find the student with the highest grade in the Python course.

---

## Task 5: Data Transformation (15 points)

1. Convert all IP addresses in `access.log` to use `xxx` for the last octet (e.g., `192.168.1.xxx`). Show the first 3 lines of the transformed output. (Hint: use `sed`.)
2. Create a new file `grades_tab.csv` where all commas in `grades.csv` are replaced with tabs. Verify with `cat`.
3. Convert all student names in `grades.csv` to uppercase. Show the output. (Hint: use `tr`.)

---

## Task 6: Pipeline Challenge (10 points)

Write a **single pipeline** (one line using pipes) for each task:

1. From `access.log`, find the IP address that had the most **failed** requests (any status code that is not 200). Show the IP and count.
2. From `grades.csv`, find the student with the highest average across all courses. (This is challenging — describe your approach even if you cannot get the exact answer with basic tools.)

---

## Rubric

| Criteria | Points |
|----------|--------|
| Status code analysis correct | 20 |
| IP address analysis correct | 20 |
| Page popularity analysis correct | 15 |
| Grade analysis correct | 20 |
| Data transformation correct | 15 |
| Pipeline challenge | 10 |
| **Total** | **100** |

### Grading Notes

- Full credit for correct output **and** efficient commands
- Partial credit for correct output with unnecessarily complex commands
- Partial credit for correct approach with minor output errors

## Submission

Submit a text file named `week03_firstname_lastname.txt` containing your commands and output for each task.

## Cleanup

When finished:

```bash
$ cd ~
$ rm -r assignment03/
```
