# Command Reference

## Overview

This document provides complete command-line instructions for working with the LA Times Data Desk notebooks repository. All commands assume you are in the repository root directory.

## Prerequisites

### System Requirements

- **Python**: Version 3.8 or higher
- **Git**: For version control operations
- **Pipenv**: For dependency management (recommended)

### Verify Prerequisites

```bash
# Check Python version
python --version
# Expected output: Python 3.8.x or higher

# Check pip availability
pip --version
# Expected output: pip x.x.x

# Check git installation
git --version
# Expected output: git version x.x.x

# Check pipenv (optional but recommended)
pipenv --version
# Expected output: pipenv, version x.x.x
```

## Installation

### Method 1: Pipenv (Recommended)

```bash
# Clone the repository
git clone https://github.com/datadesk/notebooks.git
cd notebooks

# Install dependencies using Pipenv
pipenv install

# Activate the virtual environment
pipenv shell

# Verify installation
python -c "import jinja2; print(f'Jinja2 {jinja2.__version__} installed')"
# Expected output: Jinja2 x.x.x installed
```

### Method 2: pip + venv

```bash
# Clone the repository
git clone https://github.com/datadesk/notebooks.git
cd notebooks

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Linux/Mac:
source venv/bin/activate
# On Windows:
venv\Scripts\activate

# Install dependencies
pip install Jinja2>=2.10.1

# Verify installation
pip list | grep Jinja2
# Expected output: Jinja2    x.x.x
```

### Method 3: System-wide Installation

```bash
# Clone the repository
git clone https://github.com/datadesk/notebooks.git
cd notebooks

# Install Jinja2 globally (not recommended for production)
pip install Jinja2>=2.10.1

# Or use system package manager
# Debian/Ubuntu:
sudo apt-get install python3-jinja2
# Fedora:
sudo dnf install python3-jinja2
# macOS (Homebrew):
brew install python3
pip3 install Jinja2
```

## Core Commands

### Generate README

The primary operation: regenerate README.md from CSV data.

```bash
# Standard execution
python main.py

# Expected output: (none if successful)
# Result: README.md is updated

# Verify changes
git diff README.md
```

**When to run**:
- After adding a new notebook to CSV
- After updating notebook descriptions
- After changing notebook dates
- After fixing URLs

**What it does**:
1. Reads `notebooks.csv`
2. Loads `templates/README.md`
3. Renders template with CSV data
4. Overwrites `README.md`

### Alternative Execution Methods

```bash
# Using Python 3 explicitly
python3 main.py

# Using Pipenv
pipenv run python main.py

# Direct module execution
python -m main

# With explicit path
python /home/user/notebooks/main.py
```

## Data Management

### Add New Notebook Entry

```bash
# Step 1: Edit the CSV file
nano notebooks.csv
# Or use your preferred editor:
# vim notebooks.csv
# code notebooks.csv

# Step 2: Add new line at the appropriate position (date-sorted, descending)
# Format: slug,date,description,url
# Example:
# new-analysis,2021-12-20,Description of new analysis,https://github.com/datadesk/new-analysis

# Step 3: Regenerate README
python main.py

# Step 4: Verify changes
git diff notebooks.csv README.md

# Step 5: Commit changes
git add notebooks.csv README.md
git commit -m "Added new-analysis notebook"
git push
```

### Update Existing Entry

```bash
# Step 1: Find the entry to update
grep "slug-to-update" notebooks.csv

# Step 2: Edit the CSV
nano notebooks.csv
# Make your changes

# Step 3: Regenerate README
python main.py

# Step 4: Review changes
git diff

# Step 5: Commit
git add notebooks.csv README.md
git commit -m "Updated description for slug-to-update"
git push
```

### Validate CSV Format

```bash
# Check CSV structure
python -c "
import csv
with open('notebooks.csv') as f:
    reader = csv.DictReader(f)
    for i, row in enumerate(reader, 1):
        required = ['slug', 'date', 'description', 'url']
        missing = [field for field in required if field not in row]
        if missing:
            print(f'Line {i}: Missing fields: {missing}')
        else:
            print(f'Line {i}: OK - {row[\"slug\"]}')
"

# Count entries
wc -l notebooks.csv
# Output: 40 notebooks.csv (39 notebooks + 1 header)

# View first 5 entries
head -6 notebooks.csv | column -t -s ','

# View last 5 entries
tail -5 notebooks.csv | column -t -s ','
```

### Search and Filter

```bash
# Find notebooks by keyword
grep -i "fire" notebooks.csv
# Output: Lines containing "fire"

# Find notebooks from specific year
grep "^[^,]*,2019-" notebooks.csv

# Count notebooks by year
cut -d',' -f2 notebooks.csv | cut -d'-' -f1 | sort | uniq -c
# Output:
#   1 date
#   1 2015
#   3 2016
#   6 2017
#   7 2018
#  13 2019
#   3 2021

# Find notebooks with specific domain
grep "github.com/datadesk" notebooks.csv | wc -l

# Extract all URLs
cut -d',' -f4 notebooks.csv | tail -n +2
```

## Template Management

### View Template

```bash
# Display template
cat templates/README.md

# With line numbers
cat -n templates/README.md

# View with syntax highlighting (if bat is installed)
bat templates/README.md
```

### Edit Template

```bash
# Edit template
nano templates/README.md

# After editing, test rendering
python main.py

# Check output
less README.md

# If satisfied, commit
git add templates/README.md README.md
git commit -m "Updated README template"
git push
```

### Test Template Syntax

```bash
# Validate Jinja2 syntax
python -c "
from jinja2 import Environment, FileSystemLoader
import sys

try:
    env = Environment(loader=FileSystemLoader('./templates'))
    template = env.get_template('README.md')
    print('Template syntax: OK')
except Exception as e:
    print(f'Template syntax error: {e}')
    sys.exit(1)
"
```

## Development Workflow

### Complete Workflow Example

```bash
# 1. Ensure you're on the right branch
git status
git checkout main

# 2. Pull latest changes
git pull origin main

# 3. Create feature branch (optional)
git checkout -b add-new-notebook

# 4. Edit CSV to add new entry
echo "my-analysis,2021-12-20,My new analysis,https://github.com/datadesk/my-analysis" >> notebooks.csv

# 5. Sort CSV by date (descending)
(head -1 notebooks.csv; tail -n +2 notebooks.csv | sort -t',' -k2 -r) > notebooks.csv.tmp
mv notebooks.csv.tmp notebooks.csv

# 6. Regenerate README
python main.py

# 7. Review changes
git diff

# 8. Commit if satisfied
git add notebooks.csv README.md
git commit -m "Added my-analysis notebook"

# 9. Push changes
git push origin add-new-notebook
# Or if on main:
git push origin main
```

### Quality Checks

```bash
# Check for trailing whitespace
grep -n " $" notebooks.csv
# Expected: No output

# Check for consistent field count
awk -F',' 'NF!=4 {print "Line " NR ": " $0}' notebooks.csv
# Expected: Only header or nothing

# Validate dates
cut -d',' -f2 notebooks.csv | tail -n +2 | grep -v "^[0-9]\{4\}-[0-9]\{2\}-[0-9]\{2\}$"
# Expected: No output (all dates valid)

# Check for duplicate slugs
cut -d',' -f1 notebooks.csv | tail -n +2 | sort | uniq -d
# Expected: No output (no duplicates)

# Verify URLs are HTTPS
cut -d',' -f4 notebooks.csv | grep -v "^https://"
# Expected: Only header line "url"
```

## Git Operations

### View History

```bash
# View recent commits
git log --oneline -10

# View changes to specific file
git log --oneline -- notebooks.csv

# See who edited what
git blame notebooks.csv

# View specific commit
git show 9474cbf
```

### Undo Changes

```bash
# Discard uncommitted changes to CSV
git checkout -- notebooks.csv

# Discard uncommitted changes to README
git checkout -- README.md

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Undo last commit (discard changes) - DANGEROUS
git reset --hard HEAD~1
```

### Branch Management

```bash
# Create new branch
git checkout -b feature/new-analysis

# Switch branches
git checkout main

# List all branches
git branch -a

# Delete local branch
git branch -d feature/new-analysis

# Push branch to remote
git push -u origin feature/new-analysis
```

## Maintenance Commands

### Update Dependencies

```bash
# Using Pipenv
pipenv update

# Check for outdated packages
pipenv update --outdated

# Update specific package
pipenv update jinja2

# Using pip
pip install --upgrade Jinja2

# Check current versions
pip list
```

### Backup Data

```bash
# Backup CSV file
cp notebooks.csv notebooks.csv.backup

# Backup with timestamp
cp notebooks.csv notebooks.csv.$(date +%Y%m%d)

# Create full repository backup
cd ..
tar -czf notebooks-backup-$(date +%Y%m%d).tar.gz notebooks/

# Verify backup
tar -tzf notebooks-backup-$(date +%Y%m%d).tar.gz | head
```

### Cleanup

```bash
# Remove Python cache
find . -type d -name "__pycache__" -exec rm -rf {} + 2>/dev/null
find . -type f -name "*.pyc" -delete

# Remove backup files
rm -f notebooks.csv.backup notebooks.csv.*

# Clean pip cache
pip cache purge

# Clean pipenv cache
pipenv --clear
```

## Troubleshooting Commands

### Debug Template Rendering

```bash
# Run Python in interactive mode
python -i main.py

# Then in Python prompt:
>>> object_list
# Shows loaded data

>>> len(object_list)
# Shows count

>>> object_list[0]
# Shows first entry

>>> exit()
```

### Detailed Error Output

```bash
# Run with Python verbose mode
python -v main.py

# Run with debugging
python -m pdb main.py
# Then use 'n' to step, 'c' to continue, 'q' to quit

# Check import paths
python -c "import sys; print('\n'.join(sys.path))"
```

### Verify File Permissions

```bash
# Check read permissions
ls -la notebooks.csv
# Should show: -rw-r--r--

# Check write permissions for README
ls -la README.md
# Should show: -rw-r--r--

# Fix permissions if needed
chmod 644 notebooks.csv README.md
chmod 644 templates/README.md
chmod 755 main.py
```

## Advanced Usage

### Batch Operations

```bash
# Add multiple notebooks from file
while IFS= read -r line; do
    echo "$line" >> notebooks.csv
done < new-notebooks.txt

# Regenerate and commit
python main.py
git add notebooks.csv README.md
git commit -m "Batch added notebooks"
```

### CSV Manipulation

```bash
# Export specific columns
cut -d',' -f1,3 notebooks.csv > slugs-descriptions.txt

# Filter by year and export
grep ",2019-" notebooks.csv > notebooks-2019.csv

# Count notebooks by year
awk -F',' '{print $2}' notebooks.csv | grep -o "^[0-9]\{4\}" | sort | uniq -c
```

### Automation

```bash
# Create shell script for automated updates
cat > update-readme.sh << 'EOF'
#!/bin/bash
set -e

echo "Regenerating README..."
python main.py

echo "Checking for changes..."
if git diff --quiet README.md; then
    echo "No changes detected"
else
    echo "Changes detected, committing..."
    git add README.md
    git commit -m "Auto-updated README from CSV"
    git push
fi
EOF

chmod +x update-readme.sh

# Run automation
./update-readme.sh
```

### CI/CD Integration

```bash
# Example GitHub Actions workflow
cat > .github/workflows/update-readme.yml << 'EOF'
name: Update README
on:
  push:
    paths:
      - 'notebooks.csv'
jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-python@v2
        with:
          python-version: '3.8'
      - run: pip install Jinja2>=2.10.1
      - run: python main.py
      - uses: stefanzweifel/git-auto-commit-action@v4
        with:
          commit_message: Auto-update README
          file_pattern: README.md
EOF
```

## Quick Reference

### Most Common Commands

```bash
# Daily workflow
python main.py              # Regenerate README
git diff                    # Review changes
git add notebooks.csv README.md
git commit -m "Updated notebooks"
git push

# Adding notebook
nano notebooks.csv          # Edit CSV
python main.py              # Regenerate
git diff                    # Review
git commit -am "Added notebook"

# Checking status
git status                  # Git status
cat notebooks.csv | wc -l   # Count entries
python --version            # Check Python
```

### Help and Documentation

```bash
# Python help
python --help

# Git help
git --help
git commit --help

# View README
cat README.md

# View this reference
cat docs/command-reference.md
```

## Summary

This command reference covers all common operations for the notebooks repository:

- **Installation**: Multiple methods for different environments
- **Core operations**: README generation and validation
- **Data management**: Adding, updating, searching entries
- **Development**: Complete workflow with quality checks
- **Maintenance**: Updates, backups, cleanup
- **Troubleshooting**: Debug and fix common issues
- **Advanced**: Automation and CI/CD integration

For questions or issues, refer to the repository documentation or contact the Data Desk team.
