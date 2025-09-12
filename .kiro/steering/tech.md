# Technical Stack & Build System

## Technology Stack

### Primary Format
- **Documentation**: Markdown (.md) files with structured frontmatter
- **Data Storage**: JSON files for structured consciousness data
- **Diagrams**: Mermaid (.mmd) files for visual representations
- **Images**: PNG/JPEG for charts and visual references

### File Organization
- **No Build System**: Pure documentation and data repository
- **No Dependencies**: Self-contained markdown and JSON files
- **Version Control**: Git-based with structured commit patterns

## Data Formats & Standards

### Structured Data
- **JSON Schema**: Standardized consciousness profile structures
- **ISO 8601**: Date/time formatting for birth data and timestamps
- **Confidence Scores**: Numerical validation metrics (0.0-1.0)
- **Cross-References**: Consistent linking between modalities

### Markdown Conventions
- **Headers**: Use emoji prefixes for visual organization (🌟, 🧬, 🔮, etc.)
- **Tables**: Structured data presentation with consistent column headers
- **Code Blocks**: JSON data embedded in markdown with proper syntax highlighting
- **Links**: Relative paths for internal references

## Common Operations

### Data Validation
```bash
# Validate JSON files
find . -name "*.json" -exec python -m json.tool {} \; > /dev/null

# Check markdown links
grep -r "\[.*\](" --include="*.md" .
```

### Content Search
```bash
# Find consciousness data references
grep -r "Shesh\|Cumbipuram\|13:31" --include="*.md" .

# Search numerical patterns
grep -r "\b[0-9]\{1,3\}\b" --include="*.md" .
```

### Cross-Reference Updates
```bash
# Update master index after changes
grep -r "##\|###" --include="*.md" . > temp_index.txt
```

## File Naming Conventions
- **Directories**: UPPERCASE with underscores (01_IDENTITY_CORE)
- **Files**: lowercase with underscores (witness_alchemist_profile.md)
- **JSON Data**: snake_case with descriptive names
- **Images**: descriptive names with proper extensions

## Quality Standards
- **Validation**: All numerical data must have source references
- **Consistency**: Cross-system verification required for consciousness data
- **Documentation**: Every calculation method must be documented
- **Timestamps**: All updates include "Last Updated" metadata