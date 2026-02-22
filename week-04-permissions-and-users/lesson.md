# Week 4: Permissions and Users

## Overview

Linux is a **multi-user** operating system. Multiple people (or services) can use the same machine, each with their own files and settings. The permissions system controls **who** can **read**, **write**, and **execute** each file and directory.

Understanding permissions is critical for developers: misconfigured permissions can lock you out of your own files, expose sensitive data, or prevent your application from running.

## Users and Groups

### Users

Every person (or service) that interacts with Linux has a **user account**.

```bash
$ whoami           # Your username
$ id               # Your user ID, group ID, and group memberships
$ id -u            # Just your numeric user ID
```

```bash
$ id
uid=1000(user) gid=1000(user) groups=1000(user),27(sudo)
```

### The Root User

**root** (user ID 0) is the superuser / administrator. Root can do anything on the system — read any file, kill any process, change any setting.

> **Important:** Running commands as root is powerful but dangerous. One wrong `rm` command as root can destroy the entire system.

### Groups

A **group** is a collection of users. Groups make it easy to give the same permissions to multiple people.

```bash
$ groups            # List groups you belong to
```

Common groups:
- `sudo` or `wheel` — users allowed to run `sudo`
- `www-data` — the web server user
- `docker` — users allowed to run Docker

### The `/etc/passwd` File

Every user account is listed in `/etc/passwd`:

```bash
$ cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
user:x:1000:1000:User:/home/user:/bin/bash
```

Fields (separated by `:`):
1. Username
2. Password placeholder (`x` means stored elsewhere)
3. User ID (UID)
4. Group ID (GID)
5. Comment/description
6. Home directory
7. Default shell

---

## File Permissions

### Reading Permission Strings

Run `ls -l` to see permissions:

```bash
$ ls -l
-rw-r--r-- 1 user user  1024 Feb 20 10:00 readme.txt
drwxr-xr-x 2 user user  4096 Feb 20 10:00 src/
```

The permission string `-rw-r--r--` has four parts:

```
-  rw-  r--  r--
│  │    │    │
│  │    │    └── Others (everyone else)
│  │    └─────── Group (members of the file's group)
│  └──────────── Owner (the file's owner)
└─────────────── Type (- = file, d = directory, l = symlink)
```

### Permission Types

| Symbol | Meaning | On Files | On Directories |
|--------|---------|----------|----------------|
| `r` | Read | View file contents | List directory contents (`ls`) |
| `w` | Write | Modify file contents | Create/delete files in the directory |
| `x` | Execute | Run as a program | Enter the directory (`cd`) |
| `-` | None | Permission denied | Permission denied |

### Examples

| Permission | Meaning |
|-----------|---------|
| `rwxrwxrwx` | Everyone can read, write, and execute |
| `rwxr-xr-x` | Owner: full access. Group and others: read and execute only |
| `rw-r--r--` | Owner: read/write. Group and others: read only |
| `rw-------` | Owner: read/write. Nobody else can access |
| `rwx------` | Owner: full access. Nobody else can access |

---

## Changing Permissions with `chmod`

### Symbolic Mode

```bash
$ chmod u+x script.sh        # Add execute for the owner (user)
$ chmod g+w file.txt          # Add write for the group
$ chmod o-r file.txt          # Remove read for others
$ chmod a+r file.txt          # Add read for all (user, group, others)
$ chmod u+rwx,g+rx,o+r file  # Set multiple at once
```

| Symbol | Meaning |
|--------|---------|
| `u` | User (owner) |
| `g` | Group |
| `o` | Others |
| `a` | All (user + group + others) |
| `+` | Add permission |
| `-` | Remove permission |
| `=` | Set exact permission |

### Numeric (Octal) Mode

Each permission has a numeric value:

| Permission | Value |
|-----------|-------|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |
| None (`-`) | 0 |

Add them up for each category (owner, group, others):

| Octal | Permission | Meaning |
|-------|-----------|---------|
| `755` | `rwxr-xr-x` | Owner: full. Others: read + execute |
| `644` | `rw-r--r--` | Owner: read/write. Others: read only |
| `700` | `rwx------` | Owner only: full access |
| `600` | `rw-------` | Owner only: read/write |
| `777` | `rwxrwxrwx` | Everyone: full access (avoid this) |

```bash
$ chmod 755 script.sh         # rwxr-xr-x
$ chmod 644 config.txt        # rw-r--r--
$ chmod 600 secret.key        # rw------- (private file)
```

### Recursive Permissions

```bash
$ chmod -R 755 project/       # Apply to directory and all contents
```

---

## Changing Ownership with `chown`

```bash
$ chown alice file.txt              # Change owner to alice
$ chown alice:developers file.txt   # Change owner and group
$ chown :developers file.txt        # Change group only
$ chown -R alice:team project/      # Recursive
```

> **Note:** `chown` usually requires `sudo` (root privileges). On free online terminals, you may not be able to change ownership. You can still practice with `chmod`.

---

## `sudo` — Run Commands as Root

`sudo` (superuser do) lets authorized users run commands with root privileges:

```bash
$ sudo cat /etc/shadow           # Read a protected file
$ sudo apt update                # Update package lists (Debian/Ubuntu)
```

Key points:
- You will be prompted for your password (not root's password).
- Your user must be in the `sudo` group.
- Use `sudo` only when necessary. Run normal tasks as your regular user.

> **On online terminals:** `sudo` may or may not be available depending on the terminal. If not available, you can still learn the concepts and practice with `chmod`.

---

## SSH Basics

**SSH** (Secure Shell) lets you connect to a remote Linux machine over the network.

### Connecting

```bash
$ ssh username@hostname
$ ssh user@192.168.1.100
$ ssh -p 2222 user@server.com     # Connect on a non-standard port
```

### How It Works

1. You type `ssh user@server`.
2. Your machine connects to the server over an encrypted channel.
3. The server asks for authentication (password or SSH key).
4. Once authenticated, you get a shell on the remote machine.

### SSH Keys (Passwordless Login)

SSH keys are a more secure alternative to passwords:

```bash
$ ssh-keygen -t ed25519             # Generate a key pair
```

This creates two files:
- `~/.ssh/id_ed25519` — Your **private** key (never share this)
- `~/.ssh/id_ed25519.pub` — Your **public** key (share this with servers)

```bash
$ ssh-copy-id user@server           # Copy your public key to a server
```

After this, you can log in without typing a password.

### SSH File Permissions

SSH is strict about file permissions. If permissions are too open, SSH will refuse to work:

```bash
$ chmod 700 ~/.ssh                  # Directory: owner only
$ chmod 600 ~/.ssh/id_ed25519       # Private key: owner read/write only
$ chmod 644 ~/.ssh/id_ed25519.pub   # Public key: readable by others
```

---

## Practical Permission Scenarios

### Scenario 1: Making a script executable

```bash
$ echo '#!/bin/bash' > hello.sh
$ echo 'echo "Hello from the script!"' >> hello.sh
$ ls -l hello.sh
-rw-r--r-- 1 user user 45 Feb 20 10:00 hello.sh

$ ./hello.sh
bash: ./hello.sh: Permission denied

$ chmod +x hello.sh
$ ./hello.sh
Hello from the script!
```

### Scenario 2: Protecting a configuration file

```bash
$ chmod 600 database.conf           # Only you can read/write
$ ls -l database.conf
-rw------- 1 user user 256 Feb 20 10:00 database.conf
```

### Scenario 3: Shared project directory

```bash
$ chmod 775 shared_project/         # Owner and group: full. Others: read/execute
$ chmod 664 shared_project/*.txt    # Files: owner/group read/write, others read
```

---

## Command Reference

| Command | Purpose | Example |
|---------|---------|---------|
| `whoami` | Show current user | `whoami` |
| `id` | Show user/group IDs | `id` |
| `groups` | Show group memberships | `groups` |
| `chmod` | Change file permissions | `chmod 755 script.sh` |
| `chown` | Change file ownership | `chown user:group file` |
| `sudo` | Run command as root | `sudo cat /etc/shadow` |
| `ssh` | Connect to remote machine | `ssh user@server` |
| `ssh-keygen` | Generate SSH key pair | `ssh-keygen -t ed25519` |
| `umask` | Set default permissions for new files | `umask 022` |

## Tips

- When a script will not run, the first thing to check is: does it have execute permission? (`chmod +x`)
- Use `600` for private files (keys, credentials, configs with passwords).
- Use `755` for directories and executable scripts.
- Use `644` for regular files that others should read but not modify.
- Never use `777` in production — it means anyone can do anything to the file.
- If `Permission denied` appears, check both file permissions and directory permissions. You need `x` on every directory in the path.
