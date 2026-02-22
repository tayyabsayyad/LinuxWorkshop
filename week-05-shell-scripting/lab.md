# Week 5 Lab: Write a Project Setup Script

## Objective

Build a complete Bash script step by step. By the end of this lab, you will have a reusable script that automates creating a new project directory with a configurable structure.

---

## Setup

```bash
$ cd ~
$ mkdir -p lab05 && cd lab05
```

---

## Exercise 1: Hello Script

Create your first script:

```bash
$ cat > hello.sh << 'EOF'
#!/bin/bash
echo "Hello from my first script!"
echo "I am: $(whoami)"
echo "Today is: $(date)"
echo "I am in: $(pwd)"
EOF
```

Make it executable and run it:

```bash
$ chmod +x hello.sh
$ ./hello.sh
```

**Expected output:**
```
Hello from my first script!
I am: user
Today is: Sun Feb 22 10:00:00 UTC 2026
I am in: /home/user/lab05
```

---

## Exercise 2: Variables and Arguments

Create a script that uses variables and arguments:

```bash
$ cat > greet.sh << 'EOF'
#!/bin/bash

# Variables
greeting="Welcome"
course="Linux for Developers"

# Using arguments
if [ -z "$1" ]; then
    name="Student"
else
    name="$1"
fi

echo "$greeting, $name!"
echo "You are enrolled in: $course"
echo "Script received $# argument(s)"
EOF

$ chmod +x greet.sh
```

Test with and without arguments:

```bash
$ ./greet.sh
```

**Expected output:**
```
Welcome, Student!
You are enrolled in: Linux for Developers
Script received 0 argument(s)
```

```bash
$ ./greet.sh Alice
```

**Expected output:**
```
Welcome, Alice!
You are enrolled in: Linux for Developers
Script received 1 argument(s)
```

---

## Exercise 3: Conditionals — File Checker

Create a script that checks whether a path is a file, directory, or does not exist:

```bash
$ cat > check.sh << 'EOF'
#!/bin/bash

if [ -z "$1" ]; then
    echo "Usage: $0 <path>"
    exit 1
fi

target="$1"

if [ -f "$target" ]; then
    echo "'$target' is a file"
    echo "Size: $(wc -c < "$target") bytes"
    echo "Lines: $(wc -l < "$target")"
elif [ -d "$target" ]; then
    echo "'$target' is a directory"
    echo "Contains: $(ls "$target" | wc -l) items"
else
    echo "'$target' does not exist"
fi
EOF

$ chmod +x check.sh
```

Test it:

```bash
$ ./check.sh hello.sh
```

**Expected output:**
```
'hello.sh' is a file
Size: 93 bytes
Lines: 4
```

```bash
$ ./check.sh /etc
```

**Expected output:**
```
'/etc' is a directory
Contains: <number> items
```

```bash
$ ./check.sh nonexistent
```

**Expected output:**
```
'nonexistent' does not exist
```

---

## Exercise 4: Loops — Batch File Creator

Create a script that generates multiple files:

```bash
$ cat > batch_create.sh << 'EOF'
#!/bin/bash

if [ -z "$1" ] || [ -z "$2" ]; then
    echo "Usage: $0 <prefix> <count>"
    echo "Example: $0 chapter 5"
    exit 1
fi

prefix="$1"
count="$2"

for i in $(seq 1 "$count"); do
    filename="${prefix}_${i}.txt"
    echo "This is $filename" > "$filename"
    echo "Created: $filename"
done

echo "Done! Created $count files."
EOF

$ chmod +x batch_create.sh
```

Run it:

```bash
$ ./batch_create.sh chapter 3
```

**Expected output:**
```
Created: chapter_1.txt
Created: chapter_2.txt
Created: chapter_3.txt
Done! Created 3 files.
```

Verify:

```bash
$ ls chapter_*.txt
$ cat chapter_2.txt
```

**Expected output:**
```
chapter_1.txt  chapter_2.txt  chapter_3.txt
This is chapter_2.txt
```

Clean up:

```bash
$ rm chapter_*.txt
```

---

## Exercise 5: Functions

Create a script with reusable functions:

```bash
$ cat > utils.sh << 'EOF'
#!/bin/bash

# Function: print a separator line
separator() {
    echo "================================"
}

# Function: print a header with formatting
header() {
    separator
    echo "  $1"
    separator
}

# Function: count files of a given extension
count_files() {
    local ext="$1"
    local dir="${2:-.}"    # Default to current directory
    local count
    count=$(find "$dir" -name "*.$ext" -type f 2>/dev/null | wc -l)
    echo "$count"
}

# Main script
header "File Report"
echo ""
echo "Current directory: $(pwd)"
echo "Text files: $(count_files txt)"
echo "Shell scripts: $(count_files sh)"
echo "All files: $(find . -type f | wc -l)"
echo ""
separator
EOF

$ chmod +x utils.sh
```

Run it:

```bash
$ ./utils.sh
```

**Expected output:**
```
================================
  File Report
================================

Current directory: /home/user/lab05
Text files: 0
Shell scripts: 5
All files: 5

================================
```

---

## Exercise 6: Reading Input

Create an interactive script:

```bash
$ cat > interactive.sh << 'EOF'
#!/bin/bash

read -p "What is your name? " name
read -p "What language do you code in? " language

echo ""
echo "Nice to meet you, $name!"
echo "You code in $language. Great choice!"

read -p "Create a $language project directory? (y/n) " answer

if [ "$answer" = "y" ] || [ "$answer" = "Y" ]; then
    dir_name="${name}_${language}_project"
    mkdir -p "$dir_name"
    echo "Created directory: $dir_name"
    ls -la "$dir_name"
else
    echo "No directory created. Goodbye!"
fi
EOF

$ chmod +x interactive.sh
```

Run it and interact:

```bash
$ ./interactive.sh
What is your name? Alice
What language do you code in? Python
```

**Expected output:**
```
Nice to meet you, Alice!
You code in Python. Great choice!
Create a Python project directory? (y/n) y
Created directory: Alice_Python_project
```

Clean up any created directories:

```bash
$ rm -r *_*_project 2>/dev/null
```

---

## Exercise 7: While Loop — Menu System

Create a simple menu:

```bash
$ cat > menu.sh << 'EOF'
#!/bin/bash

while true; do
    echo ""
    echo "===== System Info Menu ====="
    echo "1) Show date and time"
    echo "2) Show disk usage"
    echo "3) Show current user"
    echo "4) Show running processes (top 5)"
    echo "5) List files in current directory"
    echo "q) Quit"
    echo ""
    read -p "Choose an option: " choice

    case "$choice" in
        1) date ;;
        2) df -h 2>/dev/null || echo "df not available" ;;
        3) echo "User: $(whoami)" ;;
        4) ps aux 2>/dev/null | head -6 || echo "ps not available" ;;
        5) ls -la ;;
        q|Q) echo "Goodbye!"; break ;;
        *) echo "Invalid option: $choice" ;;
    esac
done
EOF

$ chmod +x menu.sh
```

Run it and try several options:

```bash
$ ./menu.sh
```

Try options `1`, `3`, `5`, then `q` to quit.

---

## Exercise 8: The Full Project Setup Script

Now combine everything into a complete project setup script:

```bash
$ cat > setup_project.sh << 'EOF'
#!/bin/bash
set -e

# --- Functions ---

print_header() {
    echo ""
    echo "==============================="
    echo "  $1"
    echo "==============================="
    echo ""
}

create_file() {
    local filepath="$1"
    local content="$2"
    echo "$content" > "$filepath"
    echo "  Created: $filepath"
}

# --- Input Validation ---

if [ -z "$1" ]; then
    echo "Usage: $0 <project-name> [type]"
    echo "Types: web (default), python, node"
    exit 1
fi

project="$1"
project_type="${2:-web}"

if [ -d "$project" ]; then
    echo "Error: '$project' already exists!"
    exit 1
fi

print_header "Creating $project_type project: $project"

# --- Create Common Structure ---

mkdir -p "$project"/{src,tests,docs,config}
echo "Created directories."

# --- Create Type-Specific Files ---

case "$project_type" in
    web)
        mkdir -p "$project/public"/{css,js,images}
        create_file "$project/public/index.html" "<!DOCTYPE html><html><head><title>$project</title></head><body></body></html>"
        create_file "$project/public/css/style.css" "/* $project styles */"
        create_file "$project/public/js/app.js" "// $project JavaScript"
        create_file "$project/src/server.js" "// $project server"
        ;;
    python)
        create_file "$project/src/__init__.py" ""
        create_file "$project/src/main.py" "# $project main module"
        create_file "$project/tests/__init__.py" ""
        create_file "$project/tests/test_main.py" "# Tests for $project"
        create_file "$project/requirements.txt" "# Python dependencies"
        ;;
    node)
        create_file "$project/src/index.js" "// $project entry point"
        create_file "$project/src/utils.js" "// $project utilities"
        create_file "$project/tests/index.test.js" "// Tests for $project"
        create_file "$project/package.json" "{\"name\": \"$project\", \"version\": \"1.0.0\"}"
        ;;
    *)
        echo "Unknown project type: $project_type"
        echo "Valid types: web, python, node"
        rm -r "$project"
        exit 1
        ;;
esac

# --- Create Common Files ---

create_file "$project/README.md" "# $project"
create_file "$project/.gitignore" "node_modules/\n.env\n*.log\n__pycache__/"
create_file "$project/config/settings.json" "{\"debug\": true}"

# --- Set Permissions ---

chmod 644 "$project/README.md"
chmod 600 "$project/config/settings.json"
find "$project" -type d -exec chmod 755 {} \;

# --- Summary ---

print_header "Project Created Successfully"

file_count=$(find "$project" -type f | wc -l)
dir_count=$(find "$project" -type d | wc -l)

echo "Project: $project"
echo "Type: $project_type"
echo "Files: $file_count"
echo "Directories: $dir_count"
echo ""
echo "Structure:"
find "$project" | sort
echo ""
echo "Next steps:"
echo "  cd $project"
echo "  Start coding!"
EOF

$ chmod +x setup_project.sh
```

Test with different project types:

```bash
$ ./setup_project.sh mywebsite web
```

**Expected output:**
```
===============================
  Creating web project: mywebsite
===============================

Created directories.
  Created: mywebsite/public/index.html
  Created: mywebsite/public/css/style.css
  Created: mywebsite/public/js/app.js
  Created: mywebsite/src/server.js
  Created: mywebsite/README.md
  Created: mywebsite/.gitignore
  Created: mywebsite/config/settings.json

===============================
  Project Created Successfully
===============================

Project: mywebsite
Type: web
Files: 7
Directories: 9
...
```

Test the Python type:

```bash
$ ./setup_project.sh myapp python
```

Try running it again with the same name:

```bash
$ ./setup_project.sh mywebsite web
```

**Expected output:**
```
Error: 'mywebsite' already exists!
```

---

## Wrap-Up Checklist

After completing this lab, you should be able to:

- [ ] Create a script with a shebang line and make it executable
- [ ] Use variables and command substitution
- [ ] Accept and validate command-line arguments
- [ ] Write `if`/`elif`/`else` conditionals
- [ ] Use `for` and `while` loops
- [ ] Define and call functions with arguments
- [ ] Use `case` statements for multi-way branching
- [ ] Combine all elements into a practical automation script

## Cleanup

```bash
$ cd ~
$ rm -r lab05/
```
