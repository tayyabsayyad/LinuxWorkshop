# Week 2 Lab: Organizing a Mock Project Directory

## Objective

Practice creating, copying, moving, renaming, and deleting files and directories by building and organizing a realistic project structure.

---

## Exercise 1: Create a Project Structure

Build the following directory tree from your home directory:

```bash
$ cd ~
$ mkdir -p myproject/src
$ mkdir -p myproject/docs
$ mkdir -p myproject/tests
$ mkdir myproject/assets
```

Verify the structure:

```bash
$ ls myproject/
```

**Expected output:**
```
assets  docs  src  tests
```

---

## Exercise 2: Create Files

Create the following files inside your project:

```bash
$ touch myproject/README.md
$ touch myproject/src/app.js
$ touch myproject/src/utils.js
$ touch myproject/src/config.js
$ touch myproject/tests/test_app.js
$ touch myproject/docs/setup.md
```

Add some content to the README:

```bash
$ echo "# My Project" > myproject/README.md
$ echo "A sample project for learning Linux." >> myproject/README.md
```

Verify:

```bash
$ cat myproject/README.md
```

**Expected output:**
```
# My Project
A sample project for learning Linux.
```

---

## Exercise 3: List Files in Detail

View your project with details:

```bash
$ ls -la myproject/
```

**Expected output:** A listing showing directories (`d` at the start) and files (`-` at the start), with timestamps.

Now list only the source files:

```bash
$ ls -l myproject/src/
```

**Expected output:**
```
total 0
-rw-r--r-- 1 user user 0 ... app.js
-rw-r--r-- 1 user user 0 ... config.js
-rw-r--r-- 1 user user 0 ... utils.js
```

---

## Exercise 4: Copy Files

Create a backup of the entire project:

```bash
$ cp -r myproject/ myproject_backup/
```

Verify the backup exists:

```bash
$ ls myproject_backup/
```

**Expected output:**
```
assets  docs  README.md  src  tests
```

Copy a single file:

```bash
$ cp myproject/src/app.js myproject/src/app_old.js
$ ls myproject/src/
```

**Expected output:**
```
app.js  app_old.js  config.js  utils.js
```

---

## Exercise 5: Move and Rename Files

Rename `app_old.js` to `app.backup.js`:

```bash
$ mv myproject/src/app_old.js myproject/src/app.backup.js
$ ls myproject/src/
```

**Expected output:**
```
app.backup.js  app.js  config.js  utils.js
```

Move the backup file to the docs folder:

```bash
$ mv myproject/src/app.backup.js myproject/docs/
$ ls myproject/docs/
```

**Expected output:**
```
app.backup.js  setup.md
```

---

## Exercise 6: Delete Files and Directories

Remove the backup file from docs:

```bash
$ rm myproject/docs/app.backup.js
$ ls myproject/docs/
```

**Expected output:**
```
setup.md
```

Remove the entire backup project:

```bash
$ rm -r myproject_backup/
$ ls myproject_backup/
```

**Expected output:** An error like `ls: cannot access 'myproject_backup/': No such file or directory` — confirming the deletion.

---

## Exercise 7: Using Wildcards

Create some temporary files:

```bash
$ touch myproject/temp1.log myproject/temp2.log myproject/temp3.log
$ touch myproject/notes.txt myproject/todo.txt
```

List only `.log` files:

```bash
$ ls myproject/*.log
```

**Expected output:**
```
myproject/temp1.log  myproject/temp2.log  myproject/temp3.log
```

List only `.txt` files:

```bash
$ ls myproject/*.txt
```

**Expected output:**
```
myproject/notes.txt  myproject/todo.txt
```

Delete all log files at once:

```bash
$ rm myproject/*.log
$ ls myproject/*.log
```

**Expected output:** Error — no `.log` files remain.

Clean up the text files too:

```bash
$ rm myproject/*.txt
```

---

## Exercise 8: Finding Files

Find all JavaScript files in the project:

```bash
$ find myproject/ -name "*.js"
```

**Expected output:**
```
myproject/src/app.js
myproject/src/utils.js
myproject/src/config.js
myproject/tests/test_app.js
```

Find all Markdown files:

```bash
$ find myproject/ -name "*.md"
```

**Expected output:**
```
myproject/README.md
myproject/docs/setup.md
```

Find only directories:

```bash
$ find myproject/ -type d
```

**Expected output:**
```
myproject/
myproject/assets
myproject/docs
myproject/src
myproject/tests
```

---

## Exercise 9: Checking File Types

```bash
$ file myproject/README.md
```

**Expected output:**
```
myproject/README.md: ASCII text
```

```bash
$ file myproject/src/app.js
```

**Expected output:**
```
myproject/src/app.js: empty
```

(The file is empty because we only used `touch` to create it.)

---

## Wrap-Up Checklist

After completing this lab, you should be able to:

- [ ] Create directories (including nested ones) with `mkdir`
- [ ] Create files with `touch` and add content with `echo` and redirection
- [ ] Copy files and directories with `cp` and `cp -r`
- [ ] Move and rename files with `mv`
- [ ] Delete files with `rm` and directories with `rm -r`
- [ ] Use wildcards (`*`, `?`, `[]`) to match multiple files
- [ ] Use `find` to locate files by name and type

## Cleanup

When you are finished, you can remove the lab project:

```bash
$ rm -r myproject/
```
