# Week 2 Assignment: Build a Project Scaffold

## Instructions

Complete each task in your online terminal. Record your **commands** and **output** for each task. Submit your work as described at the end.

---

## Task 1: Create the Project Structure (25 points)

Build the following directory structure from your home directory. Use the fewest commands possible.

```
portfolio/
├── public/
│   ├── css/
│   ├── js/
│   └── images/
├── src/
│   ├── components/
│   └── utils/
├── tests/
│   ├── unit/
│   └── integration/
├── docs/
├── README.md
├── LICENSE
└── .gitignore
```

**Requirements:**
1. Use `mkdir -p` to create nested directories efficiently.
2. Use `touch` to create the files.
3. Create the hidden file `.gitignore` (filenames starting with `.` are hidden).
4. Verify your structure by running `find portfolio/ | sort` and paste the output.

---

## Task 2: Add Content to Files (15 points)

1. Write the following content into `portfolio/README.md` using `echo` and redirection:
   ```
   # My Portfolio
   A personal portfolio website.
   ## Getting Started
   Run the project locally.
   ```
   (Hint: Use `>` for the first line and `>>` for subsequent lines.)

2. Write `MIT License` into `portfolio/LICENSE`.

3. Write the following lines into `portfolio/.gitignore`:
   ```
   node_modules/
   .env
   *.log
   ```

4. Verify each file with `cat` and paste the output.

---

## Task 3: Populate the Project (15 points)

Create the following files (they can be empty):

- `portfolio/src/components/header.html`
- `portfolio/src/components/footer.html`
- `portfolio/src/components/nav.html`
- `portfolio/src/utils/helpers.js`
- `portfolio/public/css/style.css`
- `portfolio/public/js/main.js`
- `portfolio/tests/unit/test_helpers.js`
- `portfolio/tests/integration/test_nav.js`

After creating them, run:

```bash
$ find portfolio/ -type f | sort
```

Paste the output. You should see all files listed.

---

## Task 4: Reorganize (20 points)

Your teammate tells you the project needs some changes:

1. **Rename** `portfolio/src/utils/` to `portfolio/src/lib/` (use `mv`).
2. **Move** `portfolio/public/js/main.js` into `portfolio/src/` (it belongs with the source code).
3. **Copy** `portfolio/README.md` into `portfolio/docs/` so there is a copy in both places.
4. **Create** a new directory `portfolio/config/` and create an empty file `portfolio/config/settings.json` inside it.
5. **Delete** the `portfolio/public/images/` directory (it is empty and not needed yet).

After all changes, run `find portfolio/ -type f | sort` and paste the output. Verify that:
- `utils/` no longer exists, `lib/` does
- `main.js` is now under `src/`
- `README.md` exists in both `portfolio/` and `portfolio/docs/`
- `config/settings.json` exists
- `images/` is gone

---

## Task 5: Wildcards and Find (15 points)

1. List all `.js` files in the project using a single `find` command. Write the command and paste the output.
2. List all `.html` files in the project using `find`. Write the command and paste the output.
3. Count the total number of files in the project using `find` and `wc`. (Hint: `find portfolio/ -type f | wc -l`.) Write the command and the number.
4. Find all files with `test` in their name. (Hint: use `find` with `-name "*test*"`.)

---

## Task 6: Cleanup Challenge (10 points)

1. Create three temporary files in `portfolio/`: `temp1.bak`, `temp2.bak`, `temp3.bak`.
2. List them using a wildcard: `ls portfolio/*.bak`.
3. Delete all `.bak` files with a single command using a wildcard.
4. Verify they are gone.
5. Finally, delete the entire `portfolio/` directory.
6. Confirm it no longer exists.

Record all commands and output.

---

## Rubric

| Criteria | Points |
|----------|--------|
| Correct directory structure created | 25 |
| File content written correctly | 15 |
| All files created in correct locations | 15 |
| Reorganization done correctly | 20 |
| Wildcard and find commands correct | 15 |
| Cleanup completed properly | 10 |
| **Total** | **100** |

## Submission

Submit a text file named `week02_firstname_lastname.txt` containing your commands and output for each task.
