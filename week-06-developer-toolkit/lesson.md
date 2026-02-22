# Week 6: The Developer Toolkit

## Overview

This final week brings together essential tools that developers use daily on Linux: **Git** for version control, **package managers** for installing software, **environment variables** for configuration, **cron** for scheduling tasks, and **process management** for monitoring running programs.

These tools build on everything you have learned in Weeks 1-5.

## Git Basics

**Git** is a version control system that tracks changes to your files. It is the standard tool for collaborating on code.

### Core Concepts

| Concept | Meaning |
|---------|---------|
| **Repository** | A project tracked by Git |
| **Commit** | A snapshot of your project at a point in time |
| **Branch** | An independent line of development |
| **Staging area** | Files prepared for the next commit |
| **Remote** | A copy of the repository on another server (e.g., GitHub) |

### Setting Up Git

```bash
$ git config --global user.name "Your Name"
$ git config --global user.email "you@example.com"
```

### Creating a Repository

```bash
$ mkdir myproject && cd myproject
$ git init
Initialized empty Git repository in /home/user/myproject/.git/
```

### The Git Workflow

```
Working Directory  →  Staging Area  →  Repository
   (edit files)      (git add)       (git commit)
```

### Basic Commands

```bash
$ git status                        # See what has changed
$ git add filename.txt              # Stage a file
$ git add .                         # Stage all changes
$ git commit -m "Add login feature" # Create a commit
$ git log                           # View commit history
$ git log --oneline                 # Compact history
$ git diff                          # See unstaged changes
$ git diff --staged                 # See staged changes
```

### Example Workflow

```bash
$ git init
$ echo "# My Project" > README.md
$ git add README.md
$ git status
$ git commit -m "Initial commit with README"

$ echo "print('hello')" > app.py
$ git add app.py
$ git commit -m "Add main application file"

$ git log --oneline
a1b2c3d Add main application file
f4e5d6c Initial commit with README
```

### Branching

```bash
$ git branch feature-login          # Create a branch
$ git checkout feature-login        # Switch to it
# or combined:
$ git checkout -b feature-login     # Create and switch

$ git branch                        # List branches
$ git checkout main                 # Switch back to main
$ git merge feature-login           # Merge the branch into main
```

### Working with Remotes

```bash
$ git remote add origin https://github.com/user/repo.git
$ git push -u origin main           # Push to remote
$ git pull origin main              # Pull from remote
$ git clone https://github.com/user/repo.git  # Clone a repo
```

### `.gitignore`

Create a `.gitignore` file to exclude files from version control:

```
node_modules/
.env
*.log
__pycache__/
.DS_Store
```

---

## Package Managers

Package managers install, update, and remove software from the command line.

### APT (Debian/Ubuntu)

```bash
$ sudo apt update                   # Update package lists
$ sudo apt install nodejs           # Install a package
$ sudo apt remove nodejs            # Remove a package
$ apt search python                 # Search for packages
$ apt list --installed              # List installed packages
```

### Other Package Managers

| Distro | Manager | Install Example |
|--------|---------|----------------|
| Debian/Ubuntu | `apt` | `sudo apt install git` |
| Fedora/RHEL | `dnf` | `sudo dnf install git` |
| Arch | `pacman` | `sudo pacman -S git` |
| Alpine | `apk` | `sudo apk add git` |

### Language-Specific Package Managers

| Language | Manager | Example |
|----------|---------|---------|
| Python | `pip` | `pip install requests` |
| Node.js | `npm` | `npm install express` |
| Ruby | `gem` | `gem install rails` |
| Rust | `cargo` | `cargo install ripgrep` |

> **On online terminals:** You may not have `sudo` access to install system packages. Focus on understanding the commands and using whatever is pre-installed.

---

## Environment Variables

Environment variables store configuration values that programs can read. They keep sensitive data (like API keys) out of your source code.

### Viewing Environment Variables

```bash
$ env                              # List all environment variables
$ echo $HOME                       # Print a specific variable
$ echo $PATH                       # The command search path
$ echo $USER                       # Current username
$ echo $SHELL                      # Current shell
```

### Setting Environment Variables

```bash
# For the current session only
$ export API_KEY="abc123"
$ echo $API_KEY
abc123

# For a single command
$ DB_HOST=localhost python app.py
```

### The `PATH` Variable

`PATH` tells the shell where to look for executable commands:

```bash
$ echo $PATH
/usr/local/bin:/usr/bin:/bin

# Add a directory to PATH
$ export PATH="$PATH:/home/user/scripts"
```

### Persistent Environment Variables

To make variables persist across sessions, add them to your shell config file:

```bash
$ echo 'export API_KEY="abc123"' >> ~/.bashrc
$ source ~/.bashrc     # Reload the config
```

### `.env` Files

Developers commonly use `.env` files to store project-specific variables:

```bash
$ cat .env
DATABASE_URL=postgres://localhost/mydb
SECRET_KEY=mysupersecretkey
DEBUG=true
```

> **Important:** Always add `.env` to `.gitignore` so secrets are not committed to version control.

### Loading `.env` in a Script

```bash
#!/bin/bash
if [ -f .env ]; then
    export $(grep -v '^#' .env | xargs)
fi
echo "Database: $DATABASE_URL"
```

---

## Process Management

### Viewing Running Processes

```bash
$ ps                              # Your processes
$ ps aux                          # All processes on the system
$ ps aux | grep python            # Find Python processes
$ top                             # Real-time process monitor (q to quit)
```

### `ps aux` Output

```
USER  PID  %CPU %MEM    VSZ   RSS TTY  STAT START   TIME COMMAND
root    1   0.0  0.1   4500  1234 ?    Ss   08:00   0:01 /sbin/init
user  123   0.5  1.2  45000 12000 pts/0 S+   09:00   0:05 python app.py
```

Key columns:
- **PID** — Process ID (unique number)
- **%CPU / %MEM** — Resource usage
- **COMMAND** — What is running

### Stopping Processes

```bash
$ kill 1234                       # Send SIGTERM (graceful stop)
$ kill -9 1234                    # Send SIGKILL (force stop)
$ killall python                  # Kill all processes named "python"
```

### Running Processes in the Background

```bash
$ python server.py &              # Run in background
[1] 1234                          # PID is 1234

$ jobs                            # List background jobs
$ fg %1                           # Bring job 1 to foreground
$ bg %1                           # Resume a stopped job in background
```

Use **Ctrl+Z** to pause a running process, then `bg` to resume it in the background.

### `nohup` — Keep Running After Logout

```bash
$ nohup python server.py &
```

The process continues running even if you close the terminal.

---

## Cron — Scheduling Tasks

**Cron** runs commands on a schedule (every minute, hour, day, etc.).

### Viewing Your Cron Jobs

```bash
$ crontab -l                      # List your cron jobs
```

### Editing Your Cron Jobs

```bash
$ crontab -e                      # Open the cron editor
```

### Cron Schedule Format

```
* * * * * command
│ │ │ │ │
│ │ │ │ └── Day of week (0-7, 0 and 7 are Sunday)
│ │ │ └──── Month (1-12)
│ │ └────── Day of month (1-31)
│ └──────── Hour (0-23)
└────────── Minute (0-59)
```

### Examples

| Schedule | Meaning |
|----------|---------|
| `0 * * * *` | Every hour, at minute 0 |
| `0 9 * * *` | Every day at 9:00 AM |
| `0 9 * * 1` | Every Monday at 9:00 AM |
| `*/5 * * * *` | Every 5 minutes |
| `0 0 * * *` | Every midnight |
| `0 9 1 * *` | First day of every month at 9:00 AM |
| `30 2 * * 0` | Every Sunday at 2:30 AM |

### Cron Job Examples

```bash
# Back up a database every night at midnight
0 0 * * * /home/user/scripts/backup.sh >> /home/user/logs/backup.log 2>&1

# Clean up temp files every Sunday at 3 AM
0 3 * * 0 find /tmp -type f -mtime +7 -delete

# Pull latest code every hour
0 * * * * cd /home/user/project && git pull
```

> **Tip:** Use full paths in cron jobs because cron runs with a minimal environment.

> **On online terminals:** `crontab` may not be available. Focus on understanding the schedule format.

---

## Useful Developer Commands

### `alias` — Create Command Shortcuts

```bash
$ alias ll='ls -la'               # Create an alias
$ alias gs='git status'
$ alias gp='git push'
$ ll                              # Now works as ls -la
```

Make aliases permanent by adding them to `~/.bashrc`:

```bash
$ echo "alias ll='ls -la'" >> ~/.bashrc
$ source ~/.bashrc
```

### `ln` — Symbolic Links

```bash
$ ln -s /path/to/original /path/to/link    # Create a symlink
$ ls -l link
lrwxrwxrwx 1 user user 20 ... link -> /path/to/original
```

### `tar` — Archive Files

```bash
$ tar -czf archive.tar.gz folder/          # Create compressed archive
$ tar -xzf archive.tar.gz                  # Extract archive
$ tar -tzf archive.tar.gz                  # List contents without extracting
```

| Flag | Meaning |
|------|---------|
| `-c` | Create archive |
| `-x` | Extract archive |
| `-z` | Compress with gzip |
| `-f` | Specify filename |
| `-t` | List contents |
| `-v` | Verbose |

### `curl` and `wget` — Download from the Web

```bash
$ curl https://api.example.com/data        # Fetch a URL
$ curl -o file.txt https://example.com/file.txt  # Save to file
$ wget https://example.com/file.txt        # Download a file
```

### `xargs` — Build Commands from Input

```bash
$ find . -name "*.tmp" | xargs rm          # Delete all .tmp files
$ cat urls.txt | xargs -I {} curl {}       # Fetch each URL in a file
```

---

## Putting It All Together

Here is how these tools work together in a typical developer workflow:

1. **Clone a project:** `git clone <url>`
2. **Install dependencies:** `pip install -r requirements.txt` or `npm install`
3. **Set environment:** `export DATABASE_URL=...` or use a `.env` file
4. **Write code:** Edit files, run tests
5. **Commit changes:** `git add . && git commit -m "message"`
6. **Push to remote:** `git push`
7. **Schedule tasks:** Set up cron for backups, monitoring
8. **Monitor processes:** Use `ps`, `top`, `kill` as needed

---

## Command Reference

| Command | Purpose | Example |
|---------|---------|---------|
| `git init` | Initialize a repository | `git init` |
| `git add` | Stage changes | `git add .` |
| `git commit` | Save a snapshot | `git commit -m "msg"` |
| `git log` | View history | `git log --oneline` |
| `git branch` | Manage branches | `git branch feature` |
| `git checkout` | Switch branches | `git checkout main` |
| `git merge` | Merge branches | `git merge feature` |
| `git push` | Push to remote | `git push origin main` |
| `git pull` | Pull from remote | `git pull` |
| `git clone` | Clone a repository | `git clone <url>` |
| `apt install` | Install packages | `sudo apt install vim` |
| `export` | Set environment variable | `export KEY="val"` |
| `env` | List all env variables | `env` |
| `ps` | List processes | `ps aux` |
| `kill` | Stop a process | `kill 1234` |
| `crontab -e` | Edit cron jobs | `crontab -e` |
| `alias` | Create shortcuts | `alias gs='git status'` |
| `tar` | Archive files | `tar -czf a.tar.gz dir/` |
| `curl` | Fetch URLs | `curl https://example.com` |

## Tips

- Commit early and often. Small, focused commits are easier to understand and revert.
- Write meaningful commit messages that explain **why**, not just what.
- Never commit secrets (`.env`, API keys, passwords). Use `.gitignore`.
- Use environment variables for anything that changes between environments (dev, staging, production).
- Use `alias` to save keystrokes on commands you run frequently.
- When a process is stuck, find its PID with `ps aux | grep <name>` and use `kill` to stop it.
