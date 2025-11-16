# Working with awesome-reverse-engineering using Claude Code

## Table of Contents

- [Overview](#overview)
- [Repository Characteristics](#repository-characteristics)
  - [What This Repository Contains](#what-this-repository-contains)
  - [What This Repository Does NOT Contain](#what-this-repository-does-not-contain)
- [Working with Large Markdown Files](#working-with-large-markdown-files)
  - [Challenge: File Size](#challenge-file-size)
  - [Solutions](#solutions)
- [Common Tasks](#common-tasks)
  - [1. Finding Specific Tools](#1-finding-specific-tools)
  - [2. Counting Resources](#2-counting-resources)
  - [3. Extracting Links](#3-extracting-links)
  - [4. Adding New Tools](#4-adding-new-tools)
  - [5. Updating Both Language Versions](#5-updating-both-language-versions)
  - [6. Verifying Links](#6-verifying-links)
  - [7. Analyzing Repository Structure](#7-analyzing-repository-structure)
  - [8. Creating Snapshots](#8-creating-snapshots)
- [Best Practices](#best-practices)
- [Repository-Specific Patterns](#repository-specific-patterns)
  - [Link Format](#link-format)
  - [Section Header Format](#section-header-format)
  - [Tool Count Format](#tool-count-format)
- [Common Patterns to Search For](#common-patterns-to-search-for)
- [Working with History](#working-with-history)
- [Git Workflow for This Repository](#git-workflow-for-this-repository)
  - [Making Changes](#making-changes)
  - [Commit Message Format](#commit-message-format)
- [Performance Considerations](#performance-considerations)
  - [Token Usage](#token-usage)
  - [Search Strategies](#search-strategies)
- [Troubleshooting](#troubleshooting)
- [Advanced Use Cases](#advanced-use-cases)
- [Integration with External Tools](#integration-with-external-tools)
- [Collaboration Tips](#collaboration-tips)
  - [When Contributing](#when-contributing)
  - [When Maintaining](#when-maintaining)
- [Command Reference](#command-reference)
  - [Read Commands](#read-commands)
  - [Search Commands (Grep)](#search-commands-grep)
  - [Edit Commands](#edit-commands)
  - [Git Commands](#git-commands)
  - [File Operations (Bash)](#file-operations-bash)
  - [Link Verification (WebFetch)](#link-verification-webfetch)
- [Conclusion](#conclusion)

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

## Command Reference

This section provides comprehensive examples of Claude Code commands for working with this repository.

### Read Commands

#### Read entire file (small files only)
```bash
Read file_path="/home/user/awesome-reverse-engineering/Readme.md"
```
**Note**: This will fail on Readme_full.md files (too large)

#### Read specific section with offset and limit
```bash
# Read lines 1000-1500 (500 lines starting from line 1000)
Read file_path="/home/user/awesome-reverse-engineering/Readme_full_en.md" offset=1000 limit=500
```

#### Read from beginning
```bash
# Read first 200 lines
Read file_path="/home/user/awesome-reverse-engineering/Readme_en.md" offset=1 limit=200
```

#### Read from end
```bash
# Use bash tail command instead
Bash command="tail -100 /home/user/awesome-reverse-engineering/Readme_en.md"
```

### Search Commands (Grep)

#### Basic search - find files containing pattern
```bash
# Find all files mentioning "Frida"
Grep pattern="Frida" path="." glob="*.md" output_mode="files_with_matches"
```

#### Search with content output
```bash
# Show lines containing "IDA plugin"
Grep pattern="IDA plugin" path="Readme_en.md" output_mode="content"
```

#### Case-insensitive search
```bash
# Find "android" regardless of case
Grep pattern="android" path="." glob="*.md" -i=true output_mode="content"
```

#### Search with context lines
```bash
# Show 3 lines before and after each match
Grep pattern="DLL injection" path="Readme_en.md" output_mode="content" -C=3

# Show 5 lines after each match
Grep pattern="tool count" path="Readme_en.md" output_mode="content" -A=5

# Show 2 lines before each match
Grep pattern="Windows" path="Readme_full_en.md" output_mode="content" -B=2
```

#### Count matches
```bash
# Count how many times "github.com" appears
Grep pattern="github\.com" path="Readme_en.md" output_mode="count"

# Count tools in a specific section
Grep pattern="https://github\.com.*IDA" path="Readme_full_en.md" output_mode="count"
```

#### Search with line numbers
```bash
# Show line numbers with results
Grep pattern="## Windows" path="Readme_en.md" output_mode="content" -n=true
```

#### Complex regex patterns
```bash
# Find section headers (starting with ##)
Grep pattern="^## " path="Readme_en.md" output_mode="content"

# Find tool counts in section headers
Grep pattern="\(\d+\) Tool" path="Readme_en.md" output_mode="content"

# Find GitHub URLs
Grep pattern="https://github\.com/[^)]*" path="Readme_en.md" output_mode="content"

# Find markdown links
Grep pattern="\[.*\]\(http[^)]*\)" path="Readme_en.md" output_mode="content"
```

#### Search specific file types
```bash
# Search only in markdown files
Grep pattern="reverse engineering" path="." type="markdown" output_mode="content"

# Search in JSON files (in history/)
Grep pattern="tool" path="history" glob="*.json" output_mode="content"
```

#### Limit output
```bash
# Show only first 20 matches
Grep pattern="plugin" path="Readme_full_en.md" output_mode="content" head_limit=20

# Skip first 10 matches, then show next 20
Grep pattern="tool" path="Readme_en.md" output_mode="content" offset=10 head_limit=20
```

### Edit Commands

#### Simple replacement
```bash
Edit file_path="/home/user/awesome-reverse-engineering/Readme_en.md"
  old_string="old text here"
  new_string="new text here"
```

#### Add new tool entry
```bash
Edit file_path="/home/user/awesome-reverse-engineering/Readme_en.md"
  old_string="- [existing-tool](https://github.com/user/existing-tool): Description
"
  new_string="- [existing-tool](https://github.com/user/existing-tool): Description
- [new-tool](https://github.com/user/new-tool): New tool description
"
```

#### Update tool count in section header
```bash
Edit file_path="/home/user/awesome-reverse-engineering/Readme_en.md"
  old_string="### [(97) Tools](#hash-id)"
  new_string="### [(98) Tools](#hash-id)"
```

#### Replace all occurrences
```bash
# Replace all instances of old URL with new URL
Edit file_path="/home/user/awesome-reverse-engineering/Readme_en.md"
  old_string="https://old-url.com"
  new_string="https://new-url.com"
  replace_all=true
```

#### Multi-line edits
```bash
# Update entire section
Edit file_path="/home/user/awesome-reverse-engineering/Readme_en.md"
  old_string="### Tools

- [tool1](url1): desc1
- [tool2](url2): desc2"
  new_string="### Tools

- [tool1](url1): updated desc1
- [tool2](url2): updated desc2
- [tool3](url3): new desc3"
```

### Git Commands

#### Check repository status
```bash
Bash command="git status"
```

#### View current branch
```bash
Bash command="git branch --show-current"
```

#### Create new branch
```bash
Bash command="git checkout -b feature/add-new-tools"
```

#### View changes
```bash
# See what changed
Bash command="git diff"

# See staged changes
Bash command="git diff --staged"

# See changes in specific file
Bash command="git diff Readme_en.md"
```

#### Stage files
```bash
# Add specific files
Bash command="git add DOCUMENTATION.md claude.md"

# Add all changed files
Bash command="git add ."

# Add all markdown files
Bash command="git add *.md"
```

#### Commit changes
```bash
# Simple commit
Bash command='git commit -m "Add new IDA plugins"'

# Commit with detailed message using heredoc
Bash command='git commit -m "$(cat <<'\''EOF'\''
Add 5 new IDA plugins for ARM analysis

- Added ida-arm-analyzer plugin
- Added arm-instruction-reference tool
- Updated IDA section tool count from 97 to 102
- Updated both English and Chinese versions
EOF
)"'
```

#### Push to remote
```bash
# Push current branch
Bash command="git push"

# Push and set upstream
Bash command="git push -u origin feature/add-new-tools"

# Push specific branch
Bash command="git push origin claude/analyze-and-document-011cj8N3FYetwLoX7y4R6Hfx"
```

#### View commit history
```bash
# Show recent commits
Bash command="git log --oneline -10"

# Show detailed history
Bash command="git log -5"

# Show changes in last commit
Bash command="git show HEAD"
```

### File Operations (Bash)

#### List files
```bash
# List all files in current directory
Bash command="ls -la"

# List markdown files
Bash command="ls -lh *.md"

# List files in history directory
Bash command="ls -lh history/"
```

#### Count lines
```bash
# Count lines in a file
Bash command="wc -l Readme_en.md"

# Count lines in all markdown files
Bash command="wc -l *.md"

# Count total lines across all versions
Bash command="wc -l Readme*.md"
```

#### View file content
```bash
# Show first 50 lines
Bash command="head -50 Readme_en.md"

# Show last 50 lines
Bash command="tail -50 Readme_en.md"

# Show specific line range (lines 100-200)
Bash command="sed -n '100,200p' Readme_en.md"
```

#### File information
```bash
# Get file size
Bash command="du -h Readme_full_en.md"

# Get all readme sizes
Bash command="du -h Readme*.md"

# File metadata
Bash command="stat Readme_en.md"
```

#### Compare files
```bash
# Compare two versions
Bash command="diff Readme.md Readme_en.md | head -50"

# Compare with history
Bash command="diff Readme_en.md history/ReverseEngineering_20191231135612_en.md | head -100"
```

### Link Verification (WebFetch)

#### Check if URL is accessible
```bash
WebFetch url="https://github.com/alphaSeclab/awesome-reverse-engineering"
  prompt="Is this repository accessible? Return status code."
```

#### Extract information from web page
```bash
WebFetch url="https://github.com/user/tool-repo"
  prompt="What is the latest release version and description of this tool?"
```

#### Verify tool repository exists
```bash
WebFetch url="https://github.com/user/ida-plugin"
  prompt="Does this repository exist? If yes, provide a brief description of what it does."
```

#### Check documentation link
```bash
WebFetch url="https://docs.example.com/reverse-engineering"
  prompt="Is this documentation page available? Summarize the main topics covered."
```

### Advanced Command Combinations

#### Find, read, and analyze a section
```bash
# Step 1: Find the line number of a section
Grep pattern="## Android Tools" path="Readme_en.md" output_mode="content" -n=true

# Step 2: Read that section (assuming it starts at line 1500)
Read file_path="Readme_en.md" offset=1500 limit=200

# Step 3: Extract GitHub links from that section
Grep pattern="https://github\.com" path="Readme_en.md" output_mode="content" offset=1500 head_limit=200
```

#### Update tool count workflow
```bash
# Step 1: Count current tools in section
Grep pattern="- \[.*\]\(https://github" path="Readme_en.md" output_mode="count" -A=0

# Step 2: Find section header with old count
Grep pattern="\(97\) Tools" path="Readme_en.md" output_mode="content" -n=true

# Step 3: Update the count
Edit file_path="Readme_en.md"
  old_string="[(97) Tools](#hash)"
  new_string="[(98) Tools](#hash)"
```

#### Bulk link validation
```bash
# Step 1: Extract all GitHub URLs
Grep pattern="https://github\.com/[^)]*" path="Readme_en.md" output_mode="content"

# Step 2: Verify specific links (repeat as needed)
WebFetch url="<extracted-url>" prompt="Is this repository accessible?"
```

#### Synchronize both language versions
```bash
# Step 1: Make change to English version
Edit file_path="Readme_en.md" old_string="old" new_string="new"

# Step 2: Make equivalent change to Chinese version
Edit file_path="Readme.md" old_string="旧文本" new_string="新文本"

# Step 3: Verify both changed
Bash command="git diff Readme.md Readme_en.md"
```

### Common Search Patterns Reference

```bash
# Find all section headers
Grep pattern="^#{1,4} " path="Readme_en.md" output_mode="content"

# Find all tool counts in headers
Grep pattern="\(\d+\)" path="Readme_en.md" output_mode="content"

# Find all GitHub repository links
Grep pattern="github\.com/[^)]*" path="Readme_en.md" output_mode="content"

# Find all tools in Windows section
Grep pattern="## Windows" path="Readme_en.md" output_mode="content" -A=500

# Find IDA-related entries
Grep pattern="IDA|ida-" path="Readme_en.md" output_mode="content" -i=true

# Find recently added sections
Grep pattern="Recent.*Add|新添加" path="." glob="*.md" output_mode="content" -i=true

# Find broken markdown links (no URL)
Grep pattern="\[.*\]\(\)" path="Readme_en.md" output_mode="content"

# Find duplicate tool names (requires multiple greps)
Grep pattern="- \[tool-name\]" path="Readme_en.md" output_mode="count"

# Extract all article links
Grep pattern="\]\(http.*\)" path="Readme_en.md" output_mode="content"

# Find empty sections (sections with no content)
Grep pattern="^###.*\n\n###" path="Readme_en.md" output_mode="content"
```

### Performance Tips

#### For large files
```bash
# Instead of reading entire file, use targeted searches
# BAD: Read file_path="Readme_full_en.md"
# GOOD: Grep pattern="specific-section" path="Readme_full_en.md"

# Use head_limit to reduce token usage
Grep pattern="tool" path="Readme_full_en.md" output_mode="content" head_limit=50

# Search in limited version first, then full version if needed
Grep pattern="android" path="Readme_en.md" output_mode="content"
```

#### Token-efficient workflow
```bash
# Use count mode first to check if worth detailed search
Grep pattern="frida" path="Readme_en.md" output_mode="count"

# If count is reasonable, then get content
Grep pattern="frida" path="Readme_en.md" output_mode="content"

# Use files_with_matches to find right file first
Grep pattern="specific-tool" path="." glob="*.md" output_mode="files_with_matches"
```

---

## Quick Reference Card

### Essential Commands
| Task | Command |
|------|---------|
| Search for tool | `Grep pattern="tool-name" path="." glob="*.md" -i=true` |
| Read section | `Read file_path="Readme_en.md" offset=1000 limit=200` |
| Add tool entry | `Edit file_path="Readme_en.md" old_string="..." new_string="..."` |
| Count resources | `Grep pattern="github\.com" path="Readme_en.md" output_mode="count"` |
| Verify link | `WebFetch url="https://..." prompt="Is this accessible?"` |
| Check git status | `Bash command="git status"` |
| View file size | `Bash command="wc -l Readme_en.md"` |
| List files | `Bash command="ls -lh *.md"` |

### File Paths
- English (limited): `/home/user/awesome-reverse-engineering/Readme_en.md`
- English (full): `/home/user/awesome-reverse-engineering/Readme_full_en.md`
- Chinese (limited): `/home/user/awesome-reverse-engineering/Readme.md`
- Chinese (full): `/home/user/awesome-reverse-engineering/Readme_full.md`
- History: `/home/user/awesome-reverse-engineering/history/`

### Common Patterns
- GitHub links: `github\.com/[^)]*`
- Section headers: `^#{1,4} `
- Tool counts: `\(\d+\)`
- Markdown links: `\[.*\]\(http[^)]*\)`
- Empty sections: `^###.*\n\n###`
