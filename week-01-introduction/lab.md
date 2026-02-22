# Week 1 Lab: Your First Linux Session

## Objective

Get comfortable with the terminal by running basic commands, navigating the filesystem, and reading command output.

## Setup

1. Open one of the online terminals from the course README:
   - **JSLinux**: https://bellard.org/jslinux/ (click "click here" under the console section)
   - **copy.sh/v86**: https://copy.sh/v86/
   - **Webminal**: https://www.webminal.org/
2. Wait for the terminal to load. You should see a prompt like `$ ` or `user@hostname:~$`.

---

## Exercise 1: Identity Check

Run each of the following commands and observe the output.

```bash
$ whoami
```

**Expected output:** Your username (e.g., `user` or `root`).

```bash
$ hostname
```

**Expected output:** The name of the machine you are connected to.

```bash
$ date
```

**Expected output:** The current date and time.

```bash
$ echo "I am learning Linux!"
```

**Expected output:**
```
I am learning Linux!
```

---

## Exercise 2: Where Am I?

Find out your current location in the filesystem.

```bash
$ pwd
```

**Expected output:** Something like `/home/user` or `/root`.

This is your **home directory** — the default starting location when you open a terminal.

---

## Exercise 3: Look Around

List the contents of your home directory.

```bash
$ ls
```

Now try the long format to see more detail:

```bash
$ ls -l
```

**Expected output:** A table showing permissions, owner, size, date, and filename for each item.

Now show hidden files too:

```bash
$ ls -la
```

**Expected output:** You should see entries starting with `.` (like `.bashrc`, `.profile`). These are hidden configuration files.

> **Question to consider:** What is the difference between the output of `ls` and `ls -la`?

---

## Exercise 4: Explore the Filesystem

Navigate to the root of the filesystem:

```bash
$ cd /
$ pwd
```

**Expected output:**
```
/
```

List what is at the root:

```bash
$ ls
```

**Expected output:** Directories like `bin`, `etc`, `home`, `tmp`, `usr`, `var`, and others.

Now explore the `/etc` directory:

```bash
$ cd /etc
$ ls
```

**Expected output:** A long list of system configuration files and directories.

Go back to your home directory:

```bash
$ cd ~
$ pwd
```

**Expected output:** Your home directory path (e.g., `/home/user`).

---

## Exercise 5: Absolute vs Relative Paths

From your home directory, navigate using a **relative path**:

```bash
$ cd /
$ ls
$ cd home
$ pwd
```

**Expected output:**
```
/home
```

Now navigate using an **absolute path** to get back home:

```bash
$ cd ~
$ pwd
```

Try the parent directory shortcut:

```bash
$ cd ..
$ pwd
```

**Expected output:** One level above your home directory (e.g., `/home`).

Go back home:

```bash
$ cd ~
```

---

## Exercise 6: Getting Help

Open the manual page for the `ls` command:

```bash
$ man ls
```

**How to use `man`:**
- Use **arrow keys** or **Page Up/Page Down** to scroll
- Press **q** to quit

> **Task:** In the `man` page for `ls`, find the flag that sorts files by modification time. Write down the flag.

If `man` is not available on your terminal, try:

```bash
$ ls --help
```

---

## Exercise 7: Command History

Run a few commands, then view your history:

```bash
$ echo "first"
$ echo "second"
$ echo "third"
$ history
```

**Expected output:** A numbered list of all commands you have run in this session.

Now press the **Up arrow** key a few times. Notice that it cycles through your previous commands. Press **Enter** to re-run one.

---

## Exercise 8: Tab Completion

Try this — type `cd /e` and then press the **Tab** key:

```bash
$ cd /e<Tab>
```

**Expected result:** The shell should auto-complete to `cd /etc` (or show options if multiple matches exist).

Navigate back home:

```bash
$ cd ~
```

Now type `ls /u` and press **Tab** twice:

```bash
$ ls /u<Tab><Tab>
```

**Expected result:** The shell should show possible completions under `/u` (like `/usr`).

---

## Wrap-Up Checklist

After completing this lab, you should be able to:

- [ ] Open an online terminal and see a prompt
- [ ] Run `whoami`, `hostname`, `date`, and `echo`
- [ ] Use `pwd` to check your current directory
- [ ] Use `ls` with `-l`, `-a`, and `-la` flags
- [ ] Use `cd` with absolute paths, relative paths, `..`, and `~`
- [ ] Open a `man` page and navigate it
- [ ] Use Tab completion and command history
