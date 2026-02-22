# Week 4 Lab: Setting Up File Permissions for a Team Project

## Objective

Practice reading, setting, and troubleshooting file permissions using `chmod`. Understand how permissions affect what users can do with files and directories.

> **Note:** On free online terminals, you may be running as `root` or a single user. The concepts still apply — focus on understanding the permission strings and `chmod` commands.

---

## Setup

```bash
$ cd ~
$ mkdir -p lab04 && cd lab04
```

---

## Exercise 1: Reading Permissions

Create some files and examine their default permissions:

```bash
$ touch regular_file.txt
$ mkdir my_directory
$ ls -la
```

**Observe:**
- What permissions does `regular_file.txt` have?
- What permissions does `my_directory/` have?
- What is the difference between file and directory default permissions?

Typical defaults:
- Files: `rw-r--r--` (644) — readable by all, writable by owner
- Directories: `rwxr-xr-x` (755) — accessible by all, writable by owner

---

## Exercise 2: Understanding Permission Strings

Create a reference chart by examining these permission strings:

```bash
$ touch file_a file_b file_c file_d
$ chmod 755 file_a
$ chmod 644 file_b
$ chmod 700 file_c
$ chmod 600 file_d
$ ls -l file_a file_b file_c file_d
```

**Expected output:**
```
-rwxr-xr-x 1 user user 0 ... file_a
-rw-r--r-- 1 user user 0 ... file_b
-rwx------ 1 user user 0 ... file_c
-rw------- 1 user user 0 ... file_d
```

For each file, identify:
1. Can the owner read it? Write it? Execute it?
2. Can group members read it?
3. Can others read it?

---

## Exercise 3: Making a Script Executable

Create a shell script:

```bash
$ echo '#!/bin/bash' > greet.sh
$ echo 'echo "Hello, $(whoami)! Today is $(date)."' >> greet.sh
```

Try to run it:

```bash
$ ./greet.sh
```

**Expected output:**
```
bash: ./greet.sh: Permission denied
```

Check the permissions:

```bash
$ ls -l greet.sh
```

The file does not have execute (`x`) permission. Fix it:

```bash
$ chmod +x greet.sh
$ ls -l greet.sh
```

**Expected output:** The permission string now includes `x` (e.g., `-rwxr-xr-x`).

Run it again:

```bash
$ ./greet.sh
```

**Expected output:**
```
Hello, user! Today is Sat Feb 22 10:00:00 UTC 2026.
```

---

## Exercise 4: Symbolic vs Numeric `chmod`

Practice both ways of setting permissions.

### Symbolic mode:

```bash
$ touch demo.txt
$ chmod u=rwx,g=rx,o=r demo.txt
$ ls -l demo.txt
```

**Expected output:** `-rwxr-xr-- ...`

```bash
$ chmod g-x,o-r demo.txt
$ ls -l demo.txt
```

**Expected output:** `-rwxr----- ...`

### Numeric mode (same results):

```bash
$ chmod 754 demo.txt
$ ls -l demo.txt
```

**Expected output:** `-rwxr-xr-- ...`

```bash
$ chmod 740 demo.txt
$ ls -l demo.txt
```

**Expected output:** `-rwxr----- ...`

### Conversion practice

Convert these manually, then verify with `chmod`:

| Octal | Expected Permission |
|-------|-------------------|
| `644` | `rw-r--r--` |
| `755` | `rwxr-xr-x` |
| `700` | `rwx------` |
| `666` | `rw-rw-rw-` |
| `750` | `rwxr-x---` |

```bash
$ chmod 666 demo.txt && ls -l demo.txt
$ chmod 750 demo.txt && ls -l demo.txt
```

---

## Exercise 5: Simulating a Team Project

Create a project directory with files that different "team members" would need different access to:

```bash
$ mkdir -p teamproject/{src,config,docs,deploy}
$ touch teamproject/src/app.py
$ touch teamproject/config/database.conf
$ touch teamproject/config/api_keys.env
$ touch teamproject/docs/readme.txt
$ touch teamproject/deploy/deploy.sh
```

Set appropriate permissions:

**Source code** — everyone should be able to read, only owner can write:

```bash
$ chmod 644 teamproject/src/app.py
```

**Configuration with secrets** — only owner should access:

```bash
$ chmod 600 teamproject/config/database.conf
$ chmod 600 teamproject/config/api_keys.env
```

**Documentation** — everyone can read, owner and group can write:

```bash
$ chmod 664 teamproject/docs/readme.txt
```

**Deploy script** — owner and group can execute, others have no access:

```bash
$ chmod 750 teamproject/deploy/deploy.sh
```

Verify all permissions:

```bash
$ ls -lR teamproject/
```

**Expected output:** Each file should have the permissions you set above.

Review checklist:
- [ ] Source code is `644` (rw-r--r--)
- [ ] Config files are `600` (rw-------)
- [ ] Docs are `664` (rw-rw-r--)
- [ ] Deploy script is `750` (rwxr-x---)

---

## Exercise 6: Directory Permissions

Understand how directory permissions work differently from files.

```bash
$ mkdir testdir
$ touch testdir/file1.txt testdir/file2.txt
$ echo "secret content" > testdir/file1.txt
```

Remove read permission from the directory:

```bash
$ chmod -r testdir
$ ls testdir/
```

**Expected output:** `ls: cannot open directory 'testdir/': Permission denied`

But you can still access a file if you know its name:

```bash
$ cat testdir/file1.txt
```

This may work because `x` (execute/search) permission is still set.

Restore read, remove execute:

```bash
$ chmod +r testdir
$ chmod -x testdir
$ ls testdir/
```

You can list the directory but cannot access files inside it.

Restore full permissions:

```bash
$ chmod 755 testdir
```

> **Key insight:** On directories, `r` = list contents, `x` = enter/access, `w` = create/delete files.

---

## Exercise 7: Permission Troubleshooting

Create a broken setup and fix it:

```bash
$ mkdir -p broken_project/src
$ echo '#!/bin/bash' > broken_project/run.sh
$ echo 'echo "Running project..."' >> broken_project/run.sh
$ echo 'print("hello")' > broken_project/src/main.py
$ echo "DB_PASS=supersecret" > broken_project/.env
```

Set intentionally wrong permissions:

```bash
$ chmod 000 broken_project/run.sh        # No one can access
$ chmod 777 broken_project/.env          # Too open (secrets exposed)
$ chmod 444 broken_project/src/main.py   # Read-only (can't edit)
```

Now fix each one:

**Problem 1:** `run.sh` cannot be read or executed.

```bash
$ chmod 755 broken_project/run.sh
$ ./broken_project/run.sh
```

**Problem 2:** `.env` contains secrets but is world-readable/writable.

```bash
$ chmod 600 broken_project/.env
$ ls -l broken_project/.env
```

**Problem 3:** `main.py` cannot be edited by the owner.

```bash
$ chmod 644 broken_project/src/main.py
$ ls -l broken_project/src/main.py
```

---

## Exercise 8: The `umask`

The `umask` controls default permissions for newly created files and directories.

```bash
$ umask
```

**Expected output:** A number like `0022` or `022`.

The umask is **subtracted** from the maximum permissions:
- Files maximum: `666` → with umask `022` → default `644`
- Directories maximum: `777` → with umask `022` → default `755`

Test it:

```bash
$ umask 077
$ touch private_file.txt
$ mkdir private_dir
$ ls -la private_file.txt private_dir
```

**Expected output:**
- `private_file.txt`: `-rw-------` (600)
- `private_dir`: `drwx------` (700)

Reset the umask:

```bash
$ umask 022
```

---

## Wrap-Up Checklist

After completing this lab, you should be able to:

- [ ] Read and interpret permission strings (`rwxr-xr-x`)
- [ ] Convert between symbolic and numeric permission formats
- [ ] Use `chmod` in both symbolic and numeric modes
- [ ] Make scripts executable with `chmod +x`
- [ ] Set appropriate permissions for different file types (code, config, secrets, scripts)
- [ ] Understand how directory permissions differ from file permissions
- [ ] Diagnose and fix common permission problems
- [ ] Understand what `umask` does

## Cleanup

```bash
$ cd ~
$ rm -r lab04/
```
