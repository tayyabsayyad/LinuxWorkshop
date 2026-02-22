# Week 5: Shell Scripting

## Overview

A **shell script** is a text file containing a sequence of commands that the shell executes automatically. Scripts let you automate repetitive tasks, combine complex pipelines into reusable tools, and build developer workflows.

This week you will learn the fundamentals of Bash scripting: variables, user input, conditionals, loops, and functions.

## Your First Script

### Creating and running a script

```bash
$ echo '#!/bin/bash' > hello.sh
$ echo 'echo "Hello, World!"' >> hello.sh
$ chmod +x hello.sh
$ ./hello.sh
Hello, World!
```

### The Shebang Line

The first line of a script should be the **shebang**:

```bash
#!/bin/bash
```

This tells the system which interpreter to use. Always include it.

### Running Scripts

Three ways to run a script:

```bash
$ ./hello.sh              # Direct execution (needs chmod +x)
$ bash hello.sh           # Explicit interpreter (no chmod needed)
$ source hello.sh         # Run in the current shell (affects your session)
```

---

## Variables

### Defining Variables

```bash
#!/bin/bash
name="Alice"
age=25
project="webapp"
```

> **Important:** No spaces around the `=` sign. `name = "Alice"` will fail.

### Using Variables

Prefix with `$` or wrap in `${}`:

```bash
echo "Hello, $name"
echo "Project: ${project}"
echo "${name} is ${age} years old"
```

### Command Substitution

Store command output in a variable:

```bash
current_date=$(date)
user=$(whoami)
file_count=$(ls | wc -l)

echo "User: $user"
echo "Date: $current_date"
echo "Files in directory: $file_count"
```

### Special Variables

| Variable | Meaning |
|----------|---------|
| `$0` | Script name |
| `$1`, `$2`, ... | Positional arguments |
| `$#` | Number of arguments |
| `$@` | All arguments as separate words |
| `$?` | Exit code of the last command (0 = success) |
| `$$` | Process ID of the script |

### Script Arguments

```bash
#!/bin/bash
# save as greet.sh
echo "Script name: $0"
echo "Hello, $1!"
echo "You provided $# arguments"
```

```bash
$ ./greet.sh Alice
Script name: ./greet.sh
Hello, Alice!
You provided 1 arguments
```

---

## Reading User Input

```bash
#!/bin/bash
echo "What is your name?"
read user_name
echo "Hello, $user_name!"
```

### `read` Options

```bash
read -p "Enter your name: " name          # Prompt on the same line
read -s -p "Enter password: " password    # Silent input (no echo)
read -t 10 -p "Quick! Enter value: " val  # Timeout after 10 seconds
```

---

## Conditionals

### `if` Statements

```bash
#!/bin/bash
if [ "$1" = "hello" ]; then
    echo "Hi there!"
elif [ "$1" = "bye" ]; then
    echo "Goodbye!"
else
    echo "I don't understand: $1"
fi
```

> **Important:** Spaces inside the brackets are required. `[ "$1"="hello" ]` will not work.

### Comparison Operators

#### String Comparisons

| Operator | Meaning |
|----------|---------|
| `=` | Equal |
| `!=` | Not equal |
| `-z "$var"` | String is empty |
| `-n "$var"` | String is not empty |

#### Numeric Comparisons

| Operator | Meaning |
|----------|---------|
| `-eq` | Equal |
| `-ne` | Not equal |
| `-gt` | Greater than |
| `-lt` | Less than |
| `-ge` | Greater than or equal |
| `-le` | Less than or equal |

```bash
#!/bin/bash
count=$1

if [ "$count" -gt 100 ]; then
    echo "That's a lot!"
elif [ "$count" -gt 10 ]; then
    echo "That's a moderate amount."
else
    echo "That's not many."
fi
```

### File Test Operators

| Operator | Meaning |
|----------|---------|
| `-f file` | File exists and is a regular file |
| `-d dir` | Directory exists |
| `-e path` | Path exists (file or directory) |
| `-r file` | File is readable |
| `-w file` | File is writable |
| `-x file` | File is executable |
| `-s file` | File exists and is not empty |

```bash
#!/bin/bash
if [ -f "$1" ]; then
    echo "$1 is a file"
    echo "Lines: $(wc -l < "$1")"
elif [ -d "$1" ]; then
    echo "$1 is a directory"
    echo "Contents: $(ls "$1" | wc -l) items"
else
    echo "$1 does not exist"
fi
```

### Logical Operators

```bash
if [ "$age" -ge 18 ] && [ "$age" -le 65 ]; then
    echo "Working age"
fi

if [ "$color" = "red" ] || [ "$color" = "blue" ]; then
    echo "Primary color"
fi

if [ ! -f "config.txt" ]; then
    echo "Config file missing!"
fi
```

---

## Loops

### `for` Loop

```bash
#!/bin/bash
# Loop over a list
for fruit in apple banana cherry; do
    echo "I like $fruit"
done
```

```bash
# Loop over files
for file in *.txt; do
    echo "Processing: $file"
    wc -l "$file"
done
```

```bash
# Loop over a range of numbers
for i in {1..5}; do
    echo "Number: $i"
done
```

```bash
# C-style for loop
for ((i=0; i<5; i++)); do
    echo "Index: $i"
done
```

### `while` Loop

```bash
#!/bin/bash
count=1
while [ "$count" -le 5 ]; do
    echo "Count: $count"
    count=$((count + 1))
done
```

### Reading a File Line by Line

```bash
#!/bin/bash
while read -r line; do
    echo "Line: $line"
done < input.txt
```

### `break` and `continue`

```bash
for i in {1..10}; do
    if [ "$i" -eq 5 ]; then
        continue    # Skip 5
    fi
    if [ "$i" -eq 8 ]; then
        break       # Stop at 8
    fi
    echo "$i"
done
# Output: 1 2 3 4 6 7
```

---

## Functions

```bash
#!/bin/bash

greet() {
    echo "Hello, $1!"
}

greet "Alice"
greet "Bob"
```

### Functions with Return Values

Functions can return an exit code (0-255) or use `echo` for output:

```bash
#!/bin/bash

is_even() {
    if [ $(($1 % 2)) -eq 0 ]; then
        return 0    # Success (true)
    else
        return 1    # Failure (false)
    fi
}

get_extension() {
    echo "${1##*.}"
}

# Using return value
if is_even 4; then
    echo "4 is even"
fi

# Capturing echo output
ext=$(get_extension "photo.jpg")
echo "Extension: $ext"    # Output: Extension: jpg
```

### Local Variables

```bash
#!/bin/bash

my_function() {
    local message="I am local"
    echo "$message"
}

my_function
echo "$message"    # Empty — local variables don't leak out
```

---

## Arithmetic

```bash
result=$((5 + 3))        # 8
result=$((10 - 4))       # 6
result=$((3 * 7))        # 21
result=$((20 / 4))       # 5
result=$((17 % 5))       # 2 (remainder)

count=0
count=$((count + 1))     # Increment
```

---

## Exit Codes

Every command returns an **exit code**. `0` means success, anything else means failure.

```bash
$ ls /etc/passwd
$ echo $?
0

$ ls /nonexistent
$ echo $?
2
```

Use `exit` in scripts to set the exit code:

```bash
#!/bin/bash
if [ -z "$1" ]; then
    echo "Error: No argument provided"
    exit 1
fi
echo "Argument: $1"
exit 0
```

---

## Practical Example: A Complete Script

```bash
#!/bin/bash
# setup_project.sh — Create a new project directory structure

# Check for project name argument
if [ -z "$1" ]; then
    echo "Usage: $0 <project-name>"
    exit 1
fi

project_name="$1"

# Check if directory already exists
if [ -d "$project_name" ]; then
    echo "Error: Directory '$project_name' already exists."
    exit 1
fi

# Create structure
echo "Creating project: $project_name"
mkdir -p "$project_name"/{src,tests,docs,config}

# Create files
touch "$project_name/README.md"
touch "$project_name/src/main.py"
touch "$project_name/tests/test_main.py"
touch "$project_name/config/settings.json"

# Add content
echo "# $project_name" > "$project_name/README.md"
echo '{"debug": false}' > "$project_name/config/settings.json"

# Set permissions
chmod 755 "$project_name"
chmod 644 "$project_name/README.md"

# Report
file_count=$(find "$project_name" -type f | wc -l)
echo "Done! Created $file_count files."
echo "Structure:"
find "$project_name" -type f | sort
```

---

## Debugging Scripts

### Print commands as they execute

```bash
$ bash -x script.sh        # Show each command before it runs
```

### Add debug output inside a script

```bash
#!/bin/bash
set -x    # Enable debug mode (print each command)
# ... your commands ...
set +x    # Disable debug mode
```

### Common Errors and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `command not found` | Missing shebang or wrong path | Add `#!/bin/bash`, use `./script.sh` |
| `Permission denied` | No execute permission | `chmod +x script.sh` |
| `unary operator expected` | Unquoted variable in `[ ]` | Use `"$var"` instead of `$var` |
| `unexpected end of file` | Missing `fi`, `done`, or quote | Check all blocks are closed |
| No spaces in `[` `]` | `[$var = "x"]` | Use `[ "$var" = "x" ]` |

---

## Command Reference

| Concept | Syntax | Example |
|---------|--------|---------|
| Variable | `name="value"` | `lang="bash"` |
| Use variable | `$name` or `${name}` | `echo "$lang"` |
| Command substitution | `$(command)` | `now=$(date)` |
| If statement | `if [ cond ]; then ... fi` | `if [ -f x ]; then echo "exists"; fi` |
| For loop | `for x in list; do ... done` | `for f in *.txt; do echo "$f"; done` |
| While loop | `while [ cond ]; do ... done` | `while read line; do echo "$line"; done` |
| Function | `name() { ... }` | `greet() { echo "hi $1"; }` |
| Arithmetic | `$((expression))` | `x=$((5 + 3))` |
| Read input | `read -p "prompt" var` | `read -p "Name: " name` |
| Exit code | `exit N` | `exit 0` |
| Script arguments | `$1`, `$2`, `$#`, `$@` | `echo "$1"` |

## Tips

- Always quote your variables: `"$var"` not `$var`. This prevents word splitting and glob expansion bugs.
- Use `set -e` at the top of scripts to exit immediately on any error.
- Use `set -u` to treat unset variables as errors.
- Start with `#!/bin/bash` and `set -euo pipefail` for robust scripts.
- Test scripts with `bash -x script.sh` to see exactly what is happening.
- Keep functions small and focused on a single task.
