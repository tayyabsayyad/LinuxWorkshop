# Week 1 Assignment: Exploring Linux

## Instructions

Complete each task below in your online terminal. For each task, record:

1. The **command(s)** you used
2. The **output** you observed

Submit your answers as a single text file or document with clearly labeled sections (Task 1, Task 2, etc.).

---

## Task 1: System Information (10 points)

Run commands to answer the following questions:

1. What is your username?
2. What is the hostname of the machine?
3. What is the current date and time?
4. What shell are you using? (Hint: try `echo $SHELL`)

---

## Task 2: Filesystem Exploration (20 points)

1. Print your current working directory.
2. Navigate to the root directory (`/`) and list its contents.
3. How many top-level directories are there under `/`? (Count them from the `ls` output.)
4. Navigate to `/tmp` and list its contents (including hidden files).
5. Return to your home directory and confirm with `pwd`.

---

## Task 3: Directory Navigation (20 points)

Starting from your home directory, perform the following sequence. After **each** `cd` command, run `pwd` and record the output.

1. `cd /var`
2. `cd log` (relative path)
3. `cd ..` (parent directory)
4. `cd ~` (home directory)
5. `cd /usr/bin` (absolute path with multiple levels)

---

## Task 4: Listing Files in Detail (20 points)

1. From your home directory, run `ls -la` and paste the full output.
2. Answer these questions about the output:
   - What does the `d` at the beginning of a line mean?
   - What does the `.` at the start of a filename mean?
   - Which column shows the file size?
   - Which column shows the last modification date?

---

## Task 5: Using Help (15 points)

1. Use `man ls` (or `ls --help`) to find the flag that sorts files by **file size** (largest first). Write down the flag.
2. Run `ls` with that flag on the `/etc` directory and paste the first 5 lines of output.
3. Use `man` or `--help` to find what the `-R` flag does for `ls`. Explain in one sentence.

---

## Task 6: Putting It Together (15 points)

1. Run a single command that lists **all files** (including hidden) in `/etc` in **long format** with **human-readable sizes**. Write the command.
2. Use `echo` to print a message that includes your username. For example: `Hello, my name is alice and I am learning Linux!` (Hint: you can use `$(whoami)` inside an echo string.)
3. Run `history` and identify the total number of commands you ran during this assignment.

---

## Rubric

| Criteria | Points |
|----------|--------|
| Correct commands used | 40 |
| Accurate output recorded | 30 |
| Questions answered correctly | 20 |
| Clean formatting and labeling | 10 |
| **Total** | **100** |

## Submission

Submit a text file named `week01_firstname_lastname.txt` containing your commands and output for each task.
