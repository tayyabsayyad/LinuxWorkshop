# Week 6 Assignment: Set Up a Complete Dev Environment (Final Project)

## Overview

This is the final assignment and counts as your **final project** (20% of your course grade). You will demonstrate mastery of all the skills learned throughout the course by setting up a complete developer environment from the command line.

You will:

1. Create a project with Git version control
2. Write shell scripts for automation
3. Configure environment variables
4. Set up scheduled tasks
5. Document everything

---

## Setup

```bash
$ cd ~
$ mkdir -p final_project && cd final_project
```

---

## Task 1: Project Initialization with Git (20 points)

### Part A: Create the project structure

Create the following structure:

```
devenv/
├── src/
│   ├── app.py
│   └── utils.py
├── tests/
│   └── test_app.py
├── scripts/
│   ├── setup.sh
│   ├── test.sh
│   └── deploy.sh
├── config/
│   ├── settings.json
│   └── .env
├── logs/
├── docs/
│   └── setup-guide.md
├── .gitignore
└── README.md
```

### Part B: Add content to files

**`src/app.py`:**
```python
# Main application module
import os

def get_config():
    return {
        "app_name": os.environ.get("APP_NAME", "MyApp"),
        "debug": os.environ.get("DEBUG", "false"),
        "port": os.environ.get("PORT", "8080")
    }

if __name__ == "__main__":
    config = get_config()
    print(f"Starting {config['app_name']} on port {config['port']}")
```

**`src/utils.py`:**
```python
# Utility functions
def format_log(level, message):
    from datetime import datetime
    timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    return f"[{timestamp}] {level}: {message}"
```

**`config/.env`:**
```
APP_NAME=DevEnvProject
DEBUG=true
PORT=3000
DATABASE_URL=postgres://localhost:5432/devdb
SECRET_KEY=change-me-in-production
```

**`config/settings.json`:**
```json
{
    "app_name": "DevEnvProject",
    "version": "1.0.0",
    "log_level": "INFO"
}
```

**`.gitignore`:**
```
config/.env
*.log
*.pyc
__pycache__/
logs/*.log
.DS_Store
```

**`README.md`:**
```
# DevEnvProject
A sample developer environment setup.

## Quick Start
1. Clone the repository
2. Run `./scripts/setup.sh`
3. Run `./scripts/test.sh`

## Scripts
- `setup.sh` - Initialize the development environment
- `test.sh` - Run all tests
- `deploy.sh` - Build and deploy the application
```

### Part C: Git workflow

1. Initialize a Git repository in `devenv/`.
2. Stage and commit the initial structure with message: `"Initial project setup"`.
3. Verify that `config/.env` is **not** tracked (it should be in `.gitignore`).
4. Run `git log --oneline` and paste the output.
5. Run `git status` and verify a clean working tree.

**Deliverable:** Paste your Git commands and output.

---

## Task 2: Automation Scripts (25 points)

Write three scripts in the `scripts/` directory.

### Script A: `setup.sh` — Environment Setup

This script should:

1. Check if `config/.env` exists. If not, create it from a template.
2. Load environment variables from `config/.env`.
3. Create the `logs/` directory if it does not exist.
4. Create an initial log file `logs/setup.log` with the setup timestamp.
5. Set correct permissions:
   - `config/.env` → `600`
   - Scripts → `755`
   - Source files → `644`
6. Print a summary of the environment.

**Example output:**
```
=== DevEnvProject Setup ===

Checking environment...
  .env file: found
  Loading environment variables...
  Creating logs directory...

Setting permissions...
  config/.env -> 600
  scripts/*.sh -> 755
  src/*.py -> 644

Environment Summary:
  APP_NAME: DevEnvProject
  DEBUG: true
  PORT: 3000
  DATABASE_URL: postgres://localhost:5432/devdb

Setup complete! Logged to logs/setup.log
```

### Script B: `test.sh` — Test Runner

This script should:

1. Print a header: "Running Tests".
2. Check that all required source files exist (`src/app.py`, `src/utils.py`).
3. Check that `config/settings.json` is valid (non-empty).
4. Run a simple syntax check on Python files: `python -c "import py_compile; py_compile.compile('src/app.py')"` (or just check if the files are non-empty if Python is not available).
5. Log results to `logs/test.log`.
6. Print a pass/fail summary.
7. Exit with code 0 if all tests pass, 1 otherwise.

**Example output:**
```
=== Running Tests ===

[PASS] src/app.py exists
[PASS] src/utils.py exists
[PASS] config/settings.json is valid
[PASS] src/app.py syntax OK
[PASS] src/utils.py syntax OK

Results: 5 passed, 0 failed
Test log saved to logs/test.log
```

### Script C: `deploy.sh` — Deploy Simulation

This script should:

1. Accept an argument for the target environment: `dev`, `staging`, or `prod`.
2. If no argument, print usage and exit.
3. If `prod`, require a confirmation prompt: `"Deploy to PRODUCTION? Type 'yes' to confirm: "`
4. Create a deployment archive: `tar -czf deploy_<env>_<timestamp>.tar.gz src/ config/settings.json README.md`
   - **Do NOT include** `config/.env` in the archive.
5. Print deployment summary including archive name and size.
6. Log the deployment to `logs/deploy.log`.

**Example output:**
```
=== Deploying to staging ===

Building archive...
  Including: src/ config/settings.json README.md
  Excluding: config/.env, logs/, *.log

Archive created: deploy_staging_20260222_103000.tar.gz
Size: 1.2K

Deployment logged to logs/deploy.log
```

**Deliverable:** Submit all three scripts.

---

## Task 3: Git Branching Workflow (15 points)

Demonstrate a proper Git branching workflow:

1. From `main`, create a branch called `feature-logging`.
2. On `feature-logging`, modify `src/app.py` to add a line: `print("Logging initialized")` at the end of the file.
3. Commit the change with message: `"Add logging initialization"`.
4. Switch back to `main`.
5. Create another branch called `feature-docs`.
6. On `feature-docs`, add a file `docs/api-reference.md` with content of your choice.
7. Commit with message: `"Add API reference documentation"`.
8. Switch back to `main`.
9. Merge `feature-logging` into `main`.
10. Merge `feature-docs` into `main`.
11. Run `git log --oneline --graph --all` and paste the output.

**Deliverable:** Paste all Git commands and the final log output.

---

## Task 4: Environment Configuration (15 points)

1. Write a script called `scripts/env_check.sh` that:
   - Checks for required environment variables: `APP_NAME`, `PORT`, `DATABASE_URL`, `SECRET_KEY`
   - For each variable, prints `[OK]` if set or `[MISSING]` if not set
   - Warns if `SECRET_KEY` is set to `change-me-in-production`
   - Warns if `DEBUG` is `true` (not recommended for production)
   - Exits with code 1 if any required variable is missing

2. Run the script **without** loading `.env` first and show the output (variables should be missing).
3. Run the script **after** loading `.env` and show the output.

**Example output (without .env):**
```
=== Environment Check ===
[MISSING] APP_NAME
[MISSING] PORT
[MISSING] DATABASE_URL
[MISSING] SECRET_KEY

FAIL: 4 required variable(s) missing
```

**Example output (with .env loaded):**
```
=== Environment Check ===
[OK] APP_NAME = DevEnvProject
[OK] PORT = 3000
[OK] DATABASE_URL = postgres://localhost:5432/devdb
[OK] SECRET_KEY = ****

WARNING: SECRET_KEY is still set to default value. Change it for production!
WARNING: DEBUG is true. Set to false for production.

PASS: All required variables are set.
```

---

## Task 5: Cron Schedule Design (10 points)

You do not need to install these cron jobs — just write the cron entries.

Write cron entries for the following tasks (provide the full cron line):

1. Run `scripts/test.sh` every day at 6:00 AM
2. Run a log rotation script every Sunday at 2:00 AM
3. Run `scripts/env_check.sh` every hour during business hours (9 AM - 5 PM, Monday-Friday)
4. Create a database backup every day at midnight
5. Clean up old deployment archives (older than 30 days) every first day of the month at 3:00 AM

For each entry, write the cron line and a comment explaining the schedule.

---

## Task 6: Final Verification (15 points)

Run through this checklist to verify your project is complete. Paste the output of each command:

1. `find devenv/ -type f | sort` — Show all files
2. `git log --oneline` — Show commit history (should have at least 4 commits)
3. `git status` — Should show a clean working tree
4. Run `./scripts/setup.sh` — Should complete without errors
5. Run `./scripts/test.sh` — Should pass all checks
6. Run `./scripts/deploy.sh staging` — Should create an archive
7. `ls -la config/.env` — Should show `600` permissions
8. `ls -la scripts/` — All `.sh` files should have `755` permissions
9. `tar -tzf deploy_staging_*.tar.gz` — Archive should NOT contain `.env`
10. `cat logs/setup.log` — Should contain setup timestamp

---

## Rubric

| Criteria | Points |
|----------|--------|
| Project structure and Git init | 20 |
| Automation scripts (setup, test, deploy) | 25 |
| Git branching workflow | 15 |
| Environment configuration | 15 |
| Cron schedule design | 10 |
| Final verification complete | 15 |
| **Total** | **100** |

### Grading Notes

- **Full credit:** Everything works, scripts are robust with error handling, Git history is clean.
- **Partial credit:** Most things work, minor issues with scripts or missing error handling.
- **Minimal credit:** Structure exists but scripts do not run or Git workflow is incomplete.

## Submission

Submit the following:

1. The entire `devenv/` directory (excluding `config/.env`)
2. A file `week06_output.txt` containing terminal output for all tasks
3. Alternatively, if your terminal supports it, submit a `script` session recording

## Final Cleanup

After submission and grading:

```bash
$ cd ~
$ rm -r final_project/
```

---

Congratulations on completing the Linux for Developers course! You now have practical skills in navigating the filesystem, processing text, managing permissions, writing shell scripts, using Git, and configuring development environments — all from the command line.
