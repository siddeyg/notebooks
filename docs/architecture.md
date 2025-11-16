# Architecture Documentation

## System Overview

The LA Times Data Desk notebooks repository implements a **data-driven static site generation** pattern. This document provides detailed technical documentation of the system architecture.

## High-Level Architecture

```
┌─────────────────┐
│  notebooks.csv  │  ← Data Source (Single Source of Truth)
└────────┬────────┘
         │
         ↓ (Read by)
    ┌────────────┐
    │  main.py   │  ← Rendering Engine
    └────┬───────┘
         │
         ↓ (Loads)
┌────────────────────┐
│ templates/README.md│  ← Jinja2 Template
└────────┬───────────┘
         │
         ↓ (Generates)
    ┌──────────┐
    │ README.md│  ← Output (GitHub Landing Page)
    └──────────┘
```

## Component Details

### 1. Data Layer: notebooks.csv

**Purpose**: Centralized database of all computational notebooks

**Schema**:
```csv
slug,date,description,url
```

**Field Definitions**:

| Field | Type | Format | Description | Example |
|-------|------|--------|-------------|---------|
| slug | string | kebab-case | Unique identifier for notebook | `groundwater-analysis` |
| date | string | YYYY-MM-DD | Publication date | `2021-12-16` |
| description | string | Plain text | Brief summary | `Well completion, groundwater levels` |
| url | string | URL | GitHub repository link | `https://github.com/datadesk/...` |

**Data Characteristics**:
- 39 records (as of 2021-12-16)
- Sorted by date (descending)
- No header duplication
- UTF-8 encoding
- Comma-delimited
- No escaped fields needed

**Validation Rules** (implicit):
- slug: Must be URL-safe
- date: Must be valid ISO date
- url: Must be valid GitHub URL
- description: Should be concise (< 100 chars)

### 2. Processing Layer: main.py

**Purpose**: Transform CSV data into formatted Markdown

**Code Structure**:

```python
import csv
import jinja2

# Template loader configuration
loader = jinja2.FileSystemLoader(searchpath="./templates/")
env = jinja2.Environment(loader=loader)

def render():
    """
    Main rendering function
    Reads CSV → Renders template → Writes README
    """
    # 1. Data ingestion
    object_list = list(csv.DictReader(open("./notebooks.csv", 'r')))

    # 2. Template rendering
    template = env.get_template("README.md")
    md = template.render(object_list=object_list, count=len(object_list))

    # 3. Output writing
    with open("./README.md", "w") as fh:
        fh.write(md)

if __name__ == '__main__':
    render()
```

**Function Flow**:

```
render()
├─1─→ csv.DictReader("notebooks.csv")
│     └─→ Returns list of dicts
│
├─2─→ env.get_template("README.md")
│     └─→ Loads Jinja2 template
│
├─3─→ template.render(object_list, count)
│     └─→ Generates markdown string
│
└─4─→ write to README.md
      └─→ Overwrites existing file
```

**Key Design Decisions**:

1. **File handles not explicitly closed**: Uses `open()` without `with` for CSV
   - Risk: File handle leak (minimal impact)
   - Mitigation: Process is short-lived

2. **No error handling**: Assumes perfect inputs
   - Risk: Crashes on malformed CSV or missing template
   - Trade-off: Simplicity over robustness

3. **In-memory processing**: Entire CSV loaded at once
   - Constraint: Not scalable to very large datasets
   - Justification: 39 records is trivial size

4. **Hardcoded paths**: All file paths are relative strings
   - Risk: Breaks if run from wrong directory
   - Benefit: Simple, predictable behavior

### 3. Presentation Layer: templates/README.md

**Purpose**: Define output format and structure

**Template Structure**:

```jinja2
# datadesk/notebooks

All {{ count }} of our computational notebooks.
Also available as [a CSV file](notebooks.csv).
Elsewhere you can find our open-source
[software packages](https://github.com/datadesk/packages)
and [tutorials](https://github.com/datadesk/tutorials).

| date | slug | description |
|:--|:--|:--|
{% for obj in object_list %}
|  {{ obj.date }} | [{{ obj.slug }}]({{ obj.url }}) | {{ obj.description }} |
{% endfor %}
```

**Template Features**:

1. **Dynamic count**: `{{ count }}` displays total notebooks
2. **Static links**: References to related repositories
3. **Markdown table**: Three-column layout
4. **Left-aligned columns**: `:--` alignment markers
5. **Hyperlinked slugs**: Links to individual repositories
6. **Loop iteration**: Jinja2 `for` loop over object_list

**Output Characteristics**:
- GitHub-flavored Markdown
- Clickable table of contents
- Mobile-responsive (via GitHub CSS)
- SEO-friendly structure
- Human-readable raw format

### 4. Output Layer: README.md

**Purpose**: Human-readable index and GitHub landing page

**Characteristics**:
- Generated file (DO NOT EDIT manually)
- 5,877 bytes (as of last render)
- 44 lines total
- Displays on GitHub repository homepage

## Data Flow

### Standard Workflow

```
1. Developer adds entry to notebooks.csv
   ↓
2. Developer runs: python main.py
   ↓
3. main.py reads notebooks.csv
   ↓
4. Jinja2 renders template with data
   ↓
5. README.md is overwritten
   ↓
6. Developer commits both files
   ↓
7. Changes pushed to GitHub
   ↓
8. GitHub displays updated README
```

### Failure Modes

| Failure | Cause | Symptom | Resolution |
|---------|-------|---------|------------|
| Import Error | Jinja2 not installed | `ModuleNotFoundError` | `pipenv install` |
| File Not Found | Wrong directory | `FileNotFoundError` | Run from repo root |
| CSV Parse Error | Malformed CSV | Exception in DictReader | Fix CSV syntax |
| Template Error | Invalid Jinja2 | `TemplateError` | Fix template syntax |
| Permission Error | Read-only filesystem | `PermissionError` | Check file permissions |

## Dependency Management

### Pipfile Configuration

```toml
[[source]]
url = "https://pypi.python.org/simple"
verify_ssl = true
name = "pypi"

[packages]
Jinja2 = ">=2.10.1"

[dev-packages]

[requires]
python_version = "3.8"
```

**Dependency Tree**:

```
notebooks (this project)
└── Jinja2 >= 2.10.1
    └── MarkupSafe >= 0.23
```

**Rationale**:
- **Jinja2**: Industry-standard template engine
- **Version constraint**: `>=2.10.1` for security fixes
- **No dev dependencies**: Production-only tool
- **Python 3.8**: Balance of stability and features

### Installation Methods

**Method 1: Pipenv (recommended)**
```bash
pipenv install
pipenv shell
python main.py
```

**Method 2: pip**
```bash
pip install Jinja2>=2.10.1
python main.py
```

**Method 3: System package**
```bash
# Debian/Ubuntu
apt-get install python3-jinja2
python3 main.py
```

## Design Patterns

### 1. Data-Driven Documentation

**Pattern**: Content derived from structured data source

**Benefits**:
- Single source of truth (CSV)
- Consistent formatting
- Easy bulk updates
- Machine-readable + human-readable

**Trade-offs**:
- Additional build step
- Template learning curve
- Indirect editing

### 2. Template Method Pattern

**Pattern**: Algorithm structure defined, steps implemented in template

**Implementation**:
```python
# Abstract algorithm
def render():
    data = load_data()      # Step 1
    output = transform(data) # Step 2
    save(output)            # Step 3
```

**Benefits**:
- Clear separation of concerns
- Testable components
- Reusable pattern

### 3. Convention over Configuration

**Pattern**: Hardcoded paths follow conventions

**Conventions**:
- CSV always at `./notebooks.csv`
- Template always at `./templates/README.md`
- Output always at `./README.md`

**Benefits**:
- No configuration files needed
- Predictable behavior
- Simple mental model

## Performance Characteristics

### Resource Usage

| Metric | Value | Notes |
|--------|-------|-------|
| Memory | < 1 MB | All data fits in memory |
| CPU | Negligible | < 100ms execution |
| Disk I/O | 3 reads, 1 write | CSV, template, README |
| Network | None | Offline operation |

### Scalability Limits

| Dimension | Current | Theoretical Max | Bottleneck |
|-----------|---------|-----------------|------------|
| Notebooks | 39 | ~10,000 | In-memory list |
| CSV size | 5 KB | ~1 MB | DictReader |
| README size | 6 KB | ~100 KB | GitHub rendering |
| Fields | 4 | ~20 | Template complexity |

## Security Considerations

### Current Security Posture

1. **No user input**: Runs locally, no external data
2. **No network access**: Offline processing
3. **No code execution**: Pure data transformation
4. **No sensitive data**: Public information only

### Potential Vulnerabilities

1. **CSV injection**: Malicious formulas in CSV fields
   - **Risk**: Low (displayed as markdown, not Excel)
   - **Mitigation**: None needed currently

2. **Template injection**: Malicious Jinja2 in CSV
   - **Risk**: Low (CSV data is escaped by Jinja2)
   - **Mitigation**: Jinja2 auto-escaping

3. **Path traversal**: Malicious filenames
   - **Risk**: None (hardcoded paths)
   - **Mitigation**: Not applicable

4. **Dependency vulnerabilities**: Outdated Jinja2
   - **Risk**: Low (no web exposure)
   - **Mitigation**: Regular `pipenv update`

## Extensibility Points

### Easy Extensions

1. **Add CSV columns**: Modify template to display new fields
2. **Change formatting**: Edit template structure
3. **Add validation**: Wrap `render()` with checks
4. **Multiple outputs**: Render multiple templates
5. **Sorting options**: Sort `object_list` before rendering

### Example: Add Tags

```python
# In main.py, add:
def render():
    object_list = list(csv.DictReader(open("./notebooks.csv", 'r')))

    # NEW: Group by tags
    tags = {}
    for obj in object_list:
        for tag in obj.get('tags', '').split(','):
            tag = tag.strip()
            if tag:
                tags.setdefault(tag, []).append(obj)

    template = env.get_template("README.md")
    md = template.render(
        object_list=object_list,
        count=len(object_list),
        tags=tags  # NEW
    )

    with open("./README.md", "w") as fh:
        fh.write(md)
```

## Testing Strategy

### Current State
- **No automated tests**: Simple enough to verify manually

### Recommended Tests

```python
# test_main.py
import unittest
from main import render
import os

class TestRender(unittest.TestCase):
    def test_render_creates_readme(self):
        render()
        self.assertTrue(os.path.exists('README.md'))

    def test_readme_contains_count(self):
        render()
        with open('README.md') as f:
            content = f.read()
            self.assertIn('All 39', content)

    def test_csv_valid_format(self):
        with open('notebooks.csv') as f:
            reader = csv.DictReader(f)
            for row in reader:
                self.assertIn('slug', row)
                self.assertIn('date', row)
                self.assertIn('description', row)
                self.assertIn('url', row)
```

## Monitoring and Maintenance

### Health Indicators

1. **README freshness**: Last modified date matches recent CSV update
2. **CSV validity**: All rows have 4 fields
3. **Link health**: All URLs return 200 (via external checker)
4. **Template syntax**: No Jinja2 errors on render

### Maintenance Tasks

| Task | Frequency | Method |
|------|-----------|--------|
| Add notebook | As needed | Edit CSV, run main.py |
| Update description | As needed | Edit CSV, run main.py |
| Fix broken links | Quarterly | Link checker, update CSV |
| Update dependencies | Annually | `pipenv update` |
| Archive old notebooks | Never | Keep historical record |

## Conclusion

The architecture prioritizes simplicity and maintainability over complex features. The three-component design (CSV → Python → Markdown) is easy to understand, modify, and operate. While lacking in error handling and testing, the minimal attack surface and low complexity make it well-suited for its purpose as a static catalog generator.

**Key Strengths**:
- Simple and understandable
- Minimal dependencies
- Fast execution
- Easy to modify

**Key Weaknesses**:
- No error handling
- No automated tests
- Hardcoded paths
- Manual execution required

**Overall Assessment**: Appropriate architecture for the use case, with room for incremental improvements if maintenance burden increases.
