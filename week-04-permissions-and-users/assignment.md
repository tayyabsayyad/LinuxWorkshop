# Week 4 Assignment: Fix Broken Permissions and Secure a Directory

## Instructions

Complete each task in your online terminal. Record your **commands** and **output** for each task. Show `ls -l` output before and after each change to demonstrate your work.

---

## Setup

```bash
$ cd ~
$ mkdir -p assignment04 && cd assignment04
```

---

## Task 1: Permission Reading (15 points)

For each of the following permission strings, answer the questions below. **Do not use the terminal** — work these out on paper or in your head.

| # | Permission String | Owner can... | Group can... | Others can... | Octal |
|---|------------------|-------------|-------------|--------------|-------|
| 1 | `-rw-r--r--` | ? | ? | ? | ? |
| 2 | `-rwxr-x---` | ? | ? | ? | ? |
| 3 | `drwx------` | ? | ? | ? | ? |
| 4 | `-r--------` | ? | ? | ? | ? |
| 5 | `-rwxrwxrwx` | ? | ? | ? | ? |

For each row, fill in:
- What the owner, group, and others can do (read/write/execute/nothing)
- The octal (numeric) equivalent

---

## Task 2: Octal to Symbolic Conversion (10 points)

Convert these octal permissions to symbolic format. Then verify your answer using `chmod` and `ls -l`.

1. `chmod 751 testfile` → What is the symbolic permission?
2. `chmod 640 testfile` → What is the symbolic permission?
3. `chmod 711 testfile` → What is the symbolic permission?
4. `chmod 444 testfile` → What is the symbolic permission?
5. `chmod 660 testfile` → What is the symbolic permission?

```bash
$ touch testfile
$ chmod 751 testfile && ls -l testfile
$ chmod 640 testfile && ls -l testfile
# ... continue for each
```

---

## Task 3: Build a Secure Project (25 points)

Create the following project structure and set permissions as specified:

```
secure_app/
├── src/
│   ├── server.py          → 644 (owner rw, everyone reads)
│   ├── database.py        → 644
│   └── auth.py            → 644
├── config/
│   ├── settings.json      → 644 (general config, readable)
│   ├── secrets.env         → 600 (contains passwords, owner only)
│   └── ssl_cert.pem       → 600 (private certificate, owner only)
├── scripts/
│   ├── start.sh           → 755 (executable by all)
│   ├── deploy.sh          → 750 (executable by owner and group only)
│   └── backup.sh          → 700 (executable by owner only)
├── logs/
│   └── app.log            → 644
└── README.md              → 644
```

**Steps:**

1. Create all directories and files.
2. Add the following content to `scripts/start.sh`:
   ```bash
   #!/bin/bash
   echo "Starting application..."
   ```
3. Add `DB_PASSWORD=s3cr3t_p4ssw0rd` to `config/secrets.env`.
4. Set all permissions as listed above.
5. Set directory permissions:
   - `secure_app/` → `755`
   - All subdirectories → `755` except `config/` → `750`
6. Run `ls -lR secure_app/` and paste the output.

**Verification questions:**
- Can others read `secrets.env`? (Should be no)
- Can others execute `deploy.sh`? (Should be no)
- Can everyone execute `start.sh`? (Should be yes)

---

## Task 4: Permission Troubleshooting (25 points)

Create the following "broken" setup and fix each problem.

### Setup:

```bash
$ mkdir -p broken/{bin,data,config}
$ echo '#!/bin/bash' > broken/bin/run.sh
$ echo 'echo "App running!"' >> broken/bin/run.sh
$ echo "important data" > broken/data/records.txt
$ echo "API_KEY=abc123" > broken/config/credentials.txt
$ echo "debug=true" > broken/config/app.conf
```

### Break it:

```bash
$ chmod 000 broken/bin/run.sh
$ chmod 777 broken/config/credentials.txt
$ chmod 444 broken/data/records.txt
$ chmod 000 broken/config
```

### Fix each problem:

**Problem 1:** `broken/bin/run.sh` — Nobody can access this file. Fix it so the owner can read, write, and execute it, and group/others can read and execute it.

**Problem 2:** `broken/config/credentials.txt` — This file contains an API key but has `777` permissions (everyone can read and modify it). Fix it so only the owner can read and write it.

> **Note:** You must first fix the `config/` directory permissions (Problem 4) before you can fix files inside it.

**Problem 3:** `broken/data/records.txt` — The owner needs to be able to write to this file but currently can only read it. Fix it while keeping group and others as read-only.

**Problem 4:** `broken/config` — The directory has no permissions at all. Fix it so the owner has full access and group can read and enter it, but others have no access.

For each problem:
1. Show the broken permission with `ls -l`
2. Write the `chmod` command to fix it
3. Show the fixed permission with `ls -l`
4. Verify the fix works (e.g., try running the script, reading the file)

---

## Task 5: Script Permission Exercise (15 points)

1. Create a script called `sysinfo.sh` that prints:
   ```
   === System Information ===
   User: <your username>
   Date: <current date>
   Hostname: <machine name>
   Shell: <current shell>
   Home: <home directory>
   ```
   (Use `whoami`, `date`, `hostname`, `echo $SHELL`, and `echo $HOME`.)

2. Try running it without execute permissions. Record the error.
3. Add execute permissions using **symbolic** mode.
4. Run it and paste the output.
5. Change permissions to `700` using **numeric** mode (only you can run it).
6. Verify with `ls -l`.

---

## Task 6: Critical Thinking (10 points)

Answer these questions in your submission (no commands needed — explain in your own words):

1. Why should you never set credentials files (like `.env` or `secrets.conf`) to `644` or `777`?
2. What is the difference between `chmod 755` and `chmod 775`? When would you use each?
3. A developer runs `chmod -R 777 /var/www/html`. Why is this a security risk? What permissions would be more appropriate?
4. Why does SSH refuse to connect if your private key file has `644` permissions? What should they be?

---

## Rubric

| Criteria | Points |
|----------|--------|
| Permission reading correct | 15 |
| Octal conversion correct | 10 |
| Secure project built correctly | 25 |
| Troubleshooting done correctly | 25 |
| Script exercise complete | 15 |
| Critical thinking answers | 10 |
| **Total** | **100** |

## Submission

Submit a text file named `week04_firstname_lastname.txt` containing your commands, output, and written answers for each task.

## Cleanup

```bash
$ cd ~
$ rm -r assignment04/
```
