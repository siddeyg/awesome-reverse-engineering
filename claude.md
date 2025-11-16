# Working with awesome-reverse-engineering using Claude Code

## Overview

This document provides guidance on using Claude Code to work with the awesome-reverse-engineering repository effectively. This repository is a large, documentation-focused project containing curated lists of reverse engineering tools and articles.

## Repository Characteristics

### What This Repository Contains
- **Documentation-only**: No executable code, only Markdown files
- **Large files**: Main README files are 3,600-8,600 lines each
- **Bilingual**: Both Chinese and English versions
- **Highly structured**: Deep hierarchical organization
- **Link-heavy**: Thousands of external GitHub and article links

### What This Repository Does NOT Contain
- No source code to compile or run
- No tests to execute
- No dependencies to install
- No build system

## Working with Large Markdown Files

### Challenge: File Size

The full version README files exceed 25,000 tokens, which is larger than Claude Code's single read limit.

### Solutions:

#### 1. Use Offset and Limit Parameters
```bash
# Read specific sections
Read file_path="/home/user/awesome-reverse-engineering/Readme_full_en.md" offset=1000 limit=500
```

#### 2. Use Grep for Targeted Searches
```bash
# Find all IDA plugins
Grep pattern="IDA" path="Readme_full_en.md" output_mode="content"

# Find specific tool types
Grep pattern="DLL.*injection" path="." glob="*.md" -i=true
```

#### 3. Work with Limited Versions
For general browsing, use the smaller files:
- `Readme.md` or `Readme_en.md` (~3,600 lines) instead of full versions

## Common Tasks

### 1. Finding Specific Tools

**Task**: Find tools related to a specific topic (e.g., "Frida", "Android debugging")

**Approach**:
```bash
# Search for tool category
Grep pattern="Frida" path="." glob="*.md" output_mode="content" -C=3

# Search with context to see surrounding tools
Grep pattern="Android.*debug" path="Readme_en.md" output_mode="content" -i=true -C=5
```

### 2. Counting Resources

**Task**: Count how many tools are in a specific category

**Approach**:
```bash
# Count DLL injection tools
Grep pattern="DLL.*injection" path="Readme_en.md" output_mode="count"

# Count articles in a section
Grep pattern="\[.*\]\(http" path="Readme_en.md" output_mode="count"
```

### 3. Extracting Links

**Task**: Extract all GitHub links for a specific category

**Approach**:
```bash
# Find GitHub repositories
Grep pattern="github\.com/[^)]*" path="Readme_en.md" output_mode="content"

# Extract links for specific tool category
Grep pattern="https://github\.com.*IDA" path="Readme_full_en.md" output_mode="content"
```

### 4. Adding New Tools

**Task**: Add a new tool to the appropriate section

**Approach**:
1. Identify the correct section using Grep
2. Read that specific section using offset/limit
3. Use Edit to add the new tool in the proper format
4. Maintain the existing formatting and structure

**Example**:
```bash
# Find the right section
Grep pattern="## Android.*Tools" path="Readme_en.md" -n=true

# Read that section
Read file_path="Readme_en.md" offset=<line_number> limit=100

# Add the tool
Edit file_path="Readme_en.md"
  old_string="<existing tools in that section>"
  new_string="<existing tools + new tool entry>"
```

### 5. Updating Both Language Versions

**Task**: Ensure changes are synchronized between Chinese and English versions

**Approach**:
1. Make changes to one version
2. Make equivalent changes to the other version
3. Consider whether to update both limited and full versions

**Important**: Changes should be made to all 4 versions when applicable:
- `Readme.md` (Chinese, limited)
- `Readme_en.md` (English, limited)
- `Readme_full.md` (Chinese, full)
- `Readme_full_en.md` (English, full)

### 6. Verifying Links

**Task**: Check if links are still valid

**Approach**:
```bash
# Extract all links
Grep pattern="https?://[^)]*" path="Readme_en.md" output_mode="content"

# Use WebFetch to verify specific links
WebFetch url="<extracted_url>" prompt="Is this page accessible?"
```

### 7. Analyzing Repository Structure

**Task**: Understand the organization and categories

**Approach**:
```bash
# Extract all section headers
Grep pattern="^#{1,4} " path="Readme_en.md" output_mode="content"

# Find category counts
Grep pattern="\(\d+\)" path="Readme_en.md" output_mode="content"
```

### 8. Creating Snapshots

**Task**: Create a new historical snapshot (like those in `/history`)

**Approach**:
1. Copy current README files
2. Rename with timestamp format: `ReverseEngineering_YYYYMMDDHHMMSS.md`
3. Place in `/history` directory
4. Consider creating JSON version if needed

## Best Practices

### 1. Search Before Browse
- Use Grep to find relevant sections before reading entire files
- This saves tokens and time

### 2. Use Appropriate File Versions
- **Limited versions** for overview and quick lookups
- **Full versions** for comprehensive research
- **English version** for international collaboration
- **Chinese version** for local context

### 3. Maintain Formatting Consistency
When editing:
- Preserve indentation (spaces vs tabs)
- Match existing link formats: `[Description](URL)`
- Keep tool counts updated in section headers: `[(XX) Category](#hash)`
- Maintain alphabetical or chronological ordering if present

### 4. Work Section by Section
- Don't try to read entire files at once
- Focus on one category or platform at a time
- Use offset/limit to read specific sections

### 5. Verify Before Committing
- Check both language versions for consistency
- Ensure links are properly formatted
- Verify no duplicate entries
- Test that table of contents links work

## Repository-Specific Patterns

### Link Format
```markdown
- [tool-name](https://github.com/user/repo): Description of the tool
- **Description**: Additional context or features
```

### Section Header Format
```markdown
## <a id="hash-id"></a>Category Name

### <a id="hash-id"></a>(Count) Subcategory Name
```

### Tool Count Format
In section headers, counts are shown as:
```markdown
[(68) Tools](#hash-id)
[(324) Articles](#hash-id)
```

These should be updated when tools are added or removed.

## Common Patterns to Search For

### Find All Tool Counts
```bash
Grep pattern="\(\d+\)" path="Readme_en.md" output_mode="content"
```

### Find GitHub Repositories
```bash
Grep pattern="github\.com/[^\)]*" path="Readme_en.md" output_mode="content"
```

### Find Broken or Empty Sections
```bash
# Look for sections with no tools listed
Grep pattern="^###.*\n\n###" path="Readme_en.md" output_mode="content"
```

### Find Recently Added Sections
```bash
Grep pattern="Recent.*Add|新添加" path="Readme_en.md" output_mode="content" -i=true
```

## Working with History

The `/history` directory contains snapshots from previous versions.

### Comparing Changes Over Time
```bash
# Read old snapshot
Read file_path="history/ReverseEngineering_20191231135612_en.md" offset=1 limit=200

# Compare with current
Read file_path="Readme_en.md" offset=1 limit=200
```

### Analyzing Growth
```bash
# Count tools in old version
Bash command="wc -l history/ReverseEngineering_20191231135612_en.md"

# Count tools in current version
Bash command="wc -l Readme_en.md"
```

## Git Workflow for This Repository

### Making Changes

1. **Create a feature branch**
```bash
git checkout -b feature/add-new-tools
```

2. **Make edits** using Edit tool

3. **Verify changes**
```bash
git diff
```

4. **Commit**
```bash
git add Readme_en.md Readme_full_en.md
git commit -m "Add new Android debugging tools"
```

5. **Push**
```bash
git push -u origin feature/add-new-tools
```

### Commit Message Format
Since this is a documentation repository, commit messages should be clear:

```
Add 5 new IDA plugins for ARM analysis

- Added ida-arm-analyzer plugin
- Added arm-instruction-reference
- Updated IDA section tool count from 97 to 102
```

## Performance Considerations

### Token Usage
- Each read of a large file consumes significant tokens
- Use targeted searches instead of full file reads
- Cache information from previous reads in your working memory

### Search Strategies
1. **Hierarchical**: Start with general searches, narrow down
2. **Context-aware**: Use -C flag to see surrounding content
3. **Iterative**: Refine search patterns based on initial results

## Troubleshooting

### Problem: File Too Large to Read
**Solution**: Use offset/limit parameters or Grep

### Problem: Can't Find Specific Tool
**Solution**: Search in full version, check both language versions

### Problem: Links Not Working
**Solution**: Use WebFetch to verify, update if needed

### Problem: Inconsistent Formatting
**Solution**: Read surrounding entries, match their format exactly

### Problem: Duplicate Entries
**Solution**: Grep for tool name before adding new entries

## Advanced Use Cases

### 1. Creating Automated Reports
Extract statistics about the repository:
```bash
# Count total tools
Grep pattern="github\.com" path="Readme_full_en.md" output_mode="count"

# Count by platform
Grep pattern="github\.com" path="Readme_full_en.md" output_mode="content" | grep -i "windows\|linux\|android\|ios"
```

### 2. Validating Repository Quality
Check for common issues:
- Broken links
- Inconsistent formatting
- Missing descriptions
- Outdated tools

### 3. Cross-Referencing with Other Repositories
Compare this repository with the related projects:
- sec-tool-list
- awesome-network-stuff
- awesome-cyber-security

### 4. Generating Custom Subsets
Extract specific categories for focused research:
```bash
# Extract all Android tools
Grep pattern="^- \[.*android" path="Readme_full_en.md" output_mode="content" -i=true
```

## Integration with External Tools

### Using with GitHub CLI
```bash
# View repository info
gh repo view alphaSeclab/awesome-reverse-engineering

# Check issues
gh issue list

# Create PR
gh pr create --title "Add new tools" --body "Description"
```

### Exporting Data
For data analysis, consider:
1. Extract links to CSV format
2. Parse JSON historical data
3. Create custom views of the data

## Collaboration Tips

### When Contributing
1. **Search first**: Ensure tool isn't already listed
2. **Follow format**: Match existing entry structure
3. **Add to all versions**: Update both languages if possible
4. **Update counts**: Increment section tool counts
5. **Test links**: Verify all URLs work
6. **Write descriptions**: Provide clear, concise descriptions

### When Maintaining
1. **Regular validation**: Check links periodically
2. **Categorization**: Move misplaced tools to correct sections
3. **Deduplication**: Remove duplicate entries
4. **Archival**: Create snapshots before major changes
5. **Documentation**: Update this guide as patterns emerge

## Conclusion

The awesome-reverse-engineering repository is a documentation-heavy project requiring careful navigation and editing. By using Claude Code's search, read, and edit capabilities effectively, you can:

- Quickly find relevant tools and articles
- Add new resources in the proper format
- Maintain consistency across language versions
- Contribute to the community's reverse engineering knowledge base

Remember: **This is a curated list, not source code**. Focus on organization, accuracy, and usefulness rather than technical implementation.

---

**Quick Reference Commands**

```bash
# Search for tool
Grep pattern="tool-name" path="." glob="*.md" -i=true

# Read section
Read file_path="Readme_en.md" offset=<line> limit=100

# Add tool
Edit file_path="Readme_en.md" old_string="..." new_string="..."

# Count resources
Grep pattern="github\.com" path="Readme_en.md" output_mode="count"

# Verify link
WebFetch url="https://..." prompt="Is this accessible?"
```
