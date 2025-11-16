# LA Times Data Desk Notebooks Repository - Analysis

## Executive Summary

This repository serves as a comprehensive catalog of computational notebooks created by the Los Angeles Times Data Desk team. It contains 39 data journalism projects spanning from 2015 to 2021, covering critical issues in California and the broader United States.

## Project Overview

**Purpose**: Centralized index of data journalism computational notebooks
**Organization**: Los Angeles Times Data Desk
**Time Span**: 2015-2021
**Total Projects**: 39 notebooks
**License**: Apache 2.0

## Architecture Analysis

### System Design

The repository implements a simple but effective static site generation pattern:

```
notebooks.csv (Data Source)
      ↓
main.py (Jinja2 Renderer)
      ↓
templates/README.md (Template)
      ↓
README.md (Generated Output)
```

### Core Components

1. **notebooks.csv** (notebooks.csv:1-40)
   - CSV database containing notebook metadata
   - Fields: slug, date, description, url
   - 39 entries representing individual projects
   - Chronologically organized (newest first)

2. **main.py** (main.py:1-23)
   - Simple Python script using Jinja2 templating
   - Reads CSV data and renders README template
   - Single function: `render()`
   - Clean separation of data and presentation

3. **templates/README.md** (templates/README.md:1-8)
   - Jinja2 template for README generation
   - Dynamic count display
   - Markdown table with sortable columns
   - Links to related resources

### Technology Stack

- **Python 3.8**: Runtime environment
- **Jinja2 >=2.10.1**: Template engine
- **Pipenv**: Dependency management
- **Git**: Version control

## Content Analysis

### Thematic Categories

The 39 notebooks fall into several key categories:

#### 1. Public Safety & Crime (11 notebooks)
- LAPD crime classification and analysis
- Homicide patterns and demographics
- Street racing fatalities
- Helicopter accident analysis
- High school proximity to homicides

#### 2. Housing & Homelessness (4 notebooks)
- Homeless arrest patterns
- Sleeping restriction policies
- Affordable housing distribution
- Vacant building complaints

#### 3. Environmental & Climate (7 notebooks)
- California wildfires (wine country, fire zones)
- Extreme heat deaths
- Groundwater analysis
- Water usage and drought
- Houston flood zones

#### 4. Demographics & Census (4 notebooks)
- Native American census analysis
- SWANA (Southwest Asian/North African) classification
- Hard-to-count census tracts
- Immigration and H2A visas

#### 5. Education (2 notebooks)
- LAUSD grade analysis
- California K12 data processing
- Kindergarten vaccination rates

#### 6. Economics & Labor (5 notebooks)
- Construction worker demographics and pay
- Agricultural worker wages
- Legal settlements by LA city
- Energy capacity and costs

#### 7. Politics & Governance (3 notebooks)
- Election results analysis
- FERC enforcement actions
- High-speed rail documentation

#### 8. Culture & Miscellaneous (3 notebooks)
- Star Wars dialogue analysis
- Kobe Bryant shot analysis
- NYRB book cover analysis
- Cannabis dispensary mapping

### Temporal Distribution

- **2021**: 3 projects (declining activity)
- **2019**: 13 projects (peak year)
- **2018**: 7 projects
- **2017**: 6 projects
- **2016**: 3 projects
- **2015**: 1 project

### Geographic Focus

- **California-specific**: ~70% of projects
- **Los Angeles-specific**: ~40% of projects
- **National scope**: ~15% of projects
- **Other regions**: ~15% (Houston, general analysis)

## Technical Insights

### Code Quality

**Strengths:**
- Clean, readable code
- Single responsibility principle
- Minimal dependencies
- Good separation of concerns
- Version controlled

**Observations:**
- Very simple architecture (appropriate for purpose)
- No error handling in main.py
- No tests included
- No validation of CSV data
- Hardcoded file paths

### Workflow Pattern

The repository uses a "data-driven documentation" pattern:

1. Add new notebook entry to `notebooks.csv`
2. Run `python main.py` to regenerate README
3. Commit both CSV and README changes
4. Push to GitHub

This ensures:
- README stays synchronized with CSV
- Human-readable output (Markdown)
- Machine-readable source (CSV)
- Easy maintenance and updates

## Historical Context

### Project Timeline

The repository shows the evolution of the LA Times Data Desk's computational journalism efforts:

- **2015-2016**: Experimental phase (4 projects)
- **2017-2018**: Rapid growth (13 projects)
- **2019**: Maturity peak (13 projects)
- **2020**: Gap in activity (0 projects)
- **2021**: Limited activity (3 projects)

The 2020 gap likely reflects pandemic disruptions and shifting newsroom priorities.

### Journalistic Impact

These notebooks represent serious investigative journalism covering:
- Racial disparities in policing
- Climate change impacts
- Housing crisis documentation
- Public health analysis
- Government accountability

Many projects resulted in published investigative pieces in the LA Times.

## Repository Structure

```
notebooks/
├── .git/                 # Version control
├── .gitignore           # Git exclusions
├── LICENSE              # Apache 2.0
├── Pipfile              # Python dependencies
├── Pipfile.lock         # Locked dependencies
├── README.md            # Generated index (DO NOT EDIT)
├── main.py              # Template renderer
├── notebooks.csv        # Data source
└── templates/
    └── README.md        # Jinja2 template
```

## Integration with Broader Ecosystem

The README links to two related repositories:

1. **datadesk/packages**: Open-source software tools
2. **datadesk/tutorials**: Educational resources

This creates a comprehensive data journalism ecosystem:
- **Notebooks** (this repo): Published analyses
- **Packages**: Reusable tools
- **Tutorials**: Educational content

## Maintenance Status

**Current State**: Low activity
- Last update: December 2021 (groundwater analysis)
- Minimal commits in recent years
- Well-maintained historical record

**Sustainability Considerations**:
- Simple architecture reduces maintenance burden
- Clear documentation enables future updates
- CSV format ensures long-term accessibility
- No complex dependencies to update

## Recommendations

### For Users

1. **Explore by theme**: Use categories above to find relevant analyses
2. **Check dates**: Note temporal context of data
3. **Follow links**: Each notebook has detailed documentation
4. **Cite properly**: Include project slug and date

### For Maintainers

1. **Add validation**: Check CSV format before rendering
2. **Add error handling**: Graceful failures in main.py
3. **Consider automation**: GitHub Actions for README generation
4. **Add metadata**: Tags, categories, or status fields to CSV
5. **Include tests**: Verify CSV structure and template rendering

### For Contributors

1. **Follow CSV format**: Maintain consistent structure
2. **Use descriptive slugs**: Clear, hyphenated names
3. **Write concise descriptions**: One-line summaries
4. **Include dates**: ISO format (YYYY-MM-DD)
5. **Test rendering**: Run main.py before committing

## Value Proposition

This repository exemplifies several best practices:

1. **Transparency**: Public access to methodology
2. **Reproducibility**: Clear links to analysis code
3. **Discoverability**: Searchable, organized catalog
4. **Reusability**: Others can learn from and adapt methods
5. **Accountability**: Public record of journalistic work

## Future Potential

### Possible Enhancements

1. **Interactive frontend**: Web-based browsing with filters
2. **API endpoint**: Programmatic access to notebook list
3. **Search functionality**: Full-text search across notebooks
4. **Tagging system**: Multiple categories per notebook
5. **Impact metrics**: Usage statistics, citations
6. **Status indicators**: Active, archived, or updated
7. **Collaborative features**: Community contributions
8. **Related projects**: Cross-linking between notebooks

### Archive Considerations

As an important historical record of data journalism (2015-2021), this repository should:

- Maintain long-term accessibility
- Document institutional knowledge
- Serve as teaching resource
- Preserve reproducible research

## Conclusion

The LA Times Data Desk notebooks repository represents a significant contribution to open data journalism. Its 39 projects document critical issues in California and beyond, covering crime, housing, environment, education, and more. The simple but effective architecture ensures maintainability and accessibility, while the public availability promotes transparency and reproducibility in journalism.

The repository serves multiple audiences:
- **Journalists**: Learning computational methods
- **Researchers**: Accessing data and methodology
- **Public**: Understanding investigations
- **Students**: Studying data journalism

Despite reduced recent activity, the repository remains a valuable historical record and reference implementation for data journalism workflows.

---

**Analysis Date**: November 16, 2025
**Repository**: https://github.com/datadesk/notebooks
**Analyzer**: Claude (Anthropic)
