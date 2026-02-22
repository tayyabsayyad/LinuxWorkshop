# Week 6 Lab: Git Workflow, Cron Jobs & Environment Configuration

## Objective

Practice using Git for version control, set up environment variables, create cron schedules, and manage processes — the essential tools in a developer's daily workflow.

---

## Setup

```bash
$ cd ~
$ mkdir -p lab06 && cd lab06
```

---

## Part 1: Git Workflow

### Exercise 1: Initialize a Repository

```bash
$ mkdir myapp && cd myapp
$ git init
```

**Expected output:**
```
Initialized empty Git repository in /home/user/lab06/myapp/.git/
```

Check the status:

```bash
$ git status
```

**Expected output:**
```
On branch main
No commits yet
nothing to commit
```

---

### Exercise 2: First Commit

Create a file and commit it:

```bash
$ echo "# My Application" > README.md
$ git status
```

**Expected output:** `README.md` appears as an untracked file.

Stage and commit:

```bash
$ git add README.md
$ git status
```

**Expected output:** `README.md` appears as a new file ready to be committed.

```bash
$ git commit -m "Initial commit: add README"
```

**Expected output:**
```
[main (root-commit) abc1234] Initial commit: add README
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
```

View the history:

```bash
$ git log --oneline
```

**Expected output:**
```
abc1234 Initial commit: add README
```

---

### Exercise 3: Making Changes

Add more files:

```bash
$ echo 'print("Hello, World!")' > app.py
$ echo 'def test_hello():' > test_app.py
$ echo '    assert True' >> test_app.py
$ mkdir config
$ echo '{"debug": true}' > config/settings.json
```

Check what changed:

```bash
$ git status
```

**Expected output:** Several untracked files.

Stage all and commit:

```bash
$ git add .
$ git commit -m "Add application files and configuration"
$ git log --oneline
```

**Expected output:** Two commits listed.

---

### Exercise 4: Viewing Differences

Modify a file and see the diff:

```bash
$ echo 'print("Hello, Linux!")' > app.py
$ git diff
```

**Expected output:**
```
diff --git a/app.py b/app.py
--- a/app.py
+++ b/app.py
@@ -1 +1 @@
-print("Hello, World!")
+print("Hello, Linux!")
```

Stage and commit the change:

```bash
$ git add app.py
$ git commit -m "Update greeting message"
```

---

### Exercise 5: Branching

Create and switch to a new branch:

```bash
$ git checkout -b feature-logging
```

**Expected output:**
```
Switched to a new branch 'feature-logging'
```

Add a new file on this branch:

```bash
$ echo 'import logging' > logger.py
$ echo 'logging.basicConfig(level=logging.INFO)' >> logger.py
$ git add logger.py
$ git commit -m "Add logging module"
```

List branches:

```bash
$ git branch
```

**Expected output:**
```
* feature-logging
  main
```

Switch back to main and merge:

```bash
$ git checkout main
$ ls        # logger.py should NOT be here yet
$ git merge feature-logging
$ ls        # logger.py should now appear
```

**Expected output:**
```
Merge made by the 'ort' strategy.
 logger.py | 2 ++
 1 file changed, 2 insertions(+)
 create mode 100644 logger.py
```

View the complete history:

```bash
$ git log --oneline --graph
```

---

### Exercise 6: `.gitignore`

Create files that should not be tracked:

```bash
$ echo "SECRET=abc123" > .env
$ mkdir -p __pycache__
$ touch __pycache__/app.cpython-39.pyc
$ echo "debug info" > app.log
```

Create a `.gitignore`:

```bash
$ cat > .gitignore << 'EOF'
.env
__pycache__/
*.log
*.pyc
EOF
```

Check status:

```bash
$ git status
```

**Expected output:** Only `.gitignore` appears as untracked. The `.env`, `__pycache__/`, and `.log` files are ignored.

Commit the `.gitignore`:

```bash
$ git add .gitignore
$ git commit -m "Add .gitignore to exclude secrets and build artifacts"
```

---

## Part 2: Environment Variables

### Exercise 7: Working with Environment Variables

View some default variables:

```bash
$ echo "Home: $HOME"
$ echo "User: $USER"
$ echo "Shell: $SHELL"
$ echo "Path: $PATH"
```

Set a custom variable:

```bash
$ export APP_ENV="development"
$ export APP_PORT=3000
$ echo "Environment: $APP_ENV"
$ echo "Port: $APP_PORT"
```

**Expected output:**
```
Environment: development
Port: 3000
```

Use a variable in a command:

```bash
$ echo "Server running on port $APP_PORT in $APP_ENV mode"
```

---

### Exercise 8: `.env` File for Projects

Create an `.env` file:

```bash
$ cd ~/lab06/myapp
$ cat > .env << 'EOF'
DATABASE_URL=postgres://localhost:5432/mydb
API_KEY=sk-abc123def456
DEBUG=true
APP_NAME=MyApp
EOF
```

Write a script that loads it:

```bash
$ cat > run.sh << 'EOF'
#!/bin/bash

# Load environment variables from .env
if [ -f .env ]; then
    export $(grep -v '^#' .env | xargs)
    echo "Environment loaded from .env"
else
    echo "Warning: .env file not found"
fi

echo "App: $APP_NAME"
echo "Database: $DATABASE_URL"
echo "Debug: $DEBUG"
echo "API Key: ${API_KEY:0:6}..." # Show only first 6 chars for security
EOF

$ chmod +x run.sh
$ ./run.sh
```

**Expected output:**
```
Environment loaded from .env
App: MyApp
Database: postgres://localhost:5432/mydb
Debug: true
API Key: sk-abc...
```

---

### Exercise 9: PATH Variable

See where your commands come from:

```bash
$ which ls
$ which git
$ which bash
```

Create a personal scripts directory and add it to PATH:

```bash
$ mkdir -p ~/bin
$ cat > ~/bin/hello << 'EOF'
#!/bin/bash
echo "Hello from your personal scripts directory!"
EOF
$ chmod +x ~/bin/hello
```

Try running it:

```bash
$ hello
```

**Expected output:** `bash: hello: command not found`

Add `~/bin` to PATH:

```bash
$ export PATH="$PATH:$HOME/bin"
$ hello
```

**Expected output:**
```
Hello from your personal scripts directory!
```

---

## Part 3: Cron Jobs

### Exercise 10: Understanding Cron Schedules

Translate the following cron expressions. Write your answers before checking below.

| Cron Expression | Your Answer |
|----------------|-------------|
| `0 9 * * *` | ? |
| `*/15 * * * *` | ? |
| `0 0 * * 0` | ? |
| `30 18 * * 1-5` | ? |
| `0 6 1 * *` | ? |

**Answers:**

| Cron Expression | Meaning |
|----------------|---------|
| `0 9 * * *` | Every day at 9:00 AM |
| `*/15 * * * *` | Every 15 minutes |
| `0 0 * * 0` | Every Sunday at midnight |
| `30 18 * * 1-5` | Monday through Friday at 6:30 PM |
| `0 6 1 * *` | First day of every month at 6:00 AM |

### Exercise 11: Writing Cron Entries

Write the cron expression for each task (do not install them, just write the line):

1. Run a backup script at 2:00 AM every day
2. Check server health every 5 minutes
3. Clean log files every Sunday at 3:00 AM
4. Send a weekly report every Friday at 5:00 PM
5. Rotate logs at midnight on the first of every month

**Answers:**

```
0 2 * * * /home/user/scripts/backup.sh
*/5 * * * * /home/user/scripts/health_check.sh
0 3 * * 0 /home/user/scripts/clean_logs.sh
0 17 * * 5 /home/user/scripts/weekly_report.sh
0 0 1 * * /home/user/scripts/rotate_logs.sh
```

### Exercise 12: Creating a Cron-Style Script

Since cron may not be available on your online terminal, simulate a cron job by writing a script that logs the time periodically:

```bash
$ cd ~/lab06
$ cat > monitor.sh << 'EOF'
#!/bin/bash
# Simulates a cron-like monitoring job

logfile="monitor.log"
echo "Monitor started at $(date)" > "$logfile"

for i in {1..5}; do
    timestamp=$(date '+%Y-%m-%d %H:%M:%S')
    echo "[$timestamp] Check #$i - System OK, User: $(whoami)" >> "$logfile"
    sleep 1
done

echo "Monitor completed. Log:"
cat "$logfile"
EOF

$ chmod +x monitor.sh
$ ./monitor.sh
```

**Expected output:**
```
Monitor completed. Log:
Monitor started at Sun Feb 22 10:00:00 UTC 2026
[2026-02-22 10:00:00] Check #1 - System OK, User: user
[2026-02-22 10:00:01] Check #2 - System OK, User: user
[2026-02-22 10:00:02] Check #3 - System OK, User: user
[2026-02-22 10:00:03] Check #4 - System OK, User: user
[2026-02-22 10:00:04] Check #5 - System OK, User: user
```

---

## Part 4: Process Management

### Exercise 13: Viewing Processes

```bash
$ ps
```

**Expected output:** A list of your current processes (at minimum, your shell and the `ps` command).

See all processes:

```bash
$ ps aux | head -10
```

Find a specific process:

```bash
$ ps aux | grep bash
```

---

### Exercise 14: Background Processes

Run a command in the background:

```bash
$ sleep 30 &
```

**Expected output:**
```
[1] 1234
```

List background jobs:

```bash
$ jobs
```

**Expected output:**
```
[1]+  Running                 sleep 30 &
```

Bring it to the foreground:

```bash
$ fg %1
```

Then press **Ctrl+C** to stop it.

---

### Exercise 15: Archiving a Project

Create an archive of your project:

```bash
$ cd ~/lab06
$ tar -czf myapp-backup.tar.gz myapp/
$ ls -lh myapp-backup.tar.gz
```

**Expected output:** A `.tar.gz` file with a small file size.

List the contents without extracting:

```bash
$ tar -tzf myapp-backup.tar.gz | head -10
```

**Expected output:** A list of files in the archive.

Extract to a new location:

```bash
$ mkdir restore-test
$ tar -xzf myapp-backup.tar.gz -C restore-test/
$ ls restore-test/myapp/
```

**Expected output:** The same files as the original project.

---

## Wrap-Up Checklist

After completing this lab, you should be able to:

- [ ] Initialize a Git repository and make commits
- [ ] View diffs, create branches, and merge
- [ ] Create and use a `.gitignore` file
- [ ] Set and use environment variables
- [ ] Load variables from a `.env` file
- [ ] Modify the `PATH` variable
- [ ] Read and write cron schedule expressions
- [ ] View and manage running processes
- [ ] Create compressed archives with `tar`

## Cleanup

```bash
$ cd ~
$ rm -r lab06/
```
