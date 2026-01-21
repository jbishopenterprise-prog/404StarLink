# 404 StarLink Copilot Instructions

## Project Overview

**404 StarLink** is a comprehensive curated catalog of security and hacking tools maintained by Knownsec 404 Lab. The project is a pure documentation repository tracking 100+ open-source security tools with detailed profiles, classifications, version updates, and metrics.

**Core Mission**: Bridge gaps in open-source security tool ecosystem by centralizing information, providing technical support, and connecting researchers with projects.

## Repository Structure

### Content Organization

- **`README.md`**: Main landing page with exhibitions (StarRank, recent updates, new projects, category links)
- **`detail/*.md`**: Individual tool profiles (~120 files) - each tool has standardized structure
- **`allprojects.md`**: Auto-generated comprehensive index of all tools
- **Classification files** (category pages):
  - `party_a.md` - Enterprise/defensive tools (EDR, compliance, analysis)
  - `reconnaissance.md` - Information gathering & reconnaissance
  - `vulnerability_assessment.md` - Vulnerability scanning & detection
  - `penetration_test.md` - Exploitation & attack tools
  - `information_analysis.md` - Data analysis & forensics
  - `intranet_tools.md` - Internal network assessment
  - `others.md` - Miscellaneous tools
- **`column/`**: Exhibition content (KCon conferences, videos, images)
- **`banner.md`**: Badge/banner template for tool authors to advertise StarLink

### Tool Profile Template (`detail/*.md`)

Each tool file follows this structure:
1. **Header**: Tool name with GitHub link + auto-generated badge section (language, author, stars, version, join date)
2. **新增功能 (New Features)**: Latest updates and improvements
3. **简介 (Introduction)**: Tool summary
4. **主要功能 (Main Features)**: Numbered feature list with sub-categories
5. **工作原理 (How It Works)**: Technical architecture/mechanism details
6. **使用场景 (Use Cases)**: Real-world application scenarios
7. **最近更新 (Recent Updates)**: Version history and changelog
8. **项目信息 (Project Info)**: Links, author, language, etc.

## Key Patterns & Conventions

### Content Patterns

- **All content is in Chinese** (simplified Chinese) with some bilingual sections
- **Structured markdown** with clear hierarchy using `#`, `##`, `###` headings
- **Auto-generated sections** marked with HTML comments: `<!--auto_detail_badge_begin...` and `<!--auto_index_exhibition_end...-->` - preserve these during edits
- **Standardized links**: `[tool-name](detail/tool-name.md)` format for cross-references
- **Tool badges**: Use standardized GitHub badge format for language, author, stars, version

### Metadata Extraction

Tool information is tracked but embedded in markdown:
- **Version**: Referenced in "Version" badge and recent updates section
- **Join Date**: Recorded in badge and exhibition timeline
- **GitHub Stars**: Shown in StarRank table
- **Author**: In badge and project info section

### Classification & Categorization

- Tools often appear in **multiple categories** (e.g., a tool in both `party_a.md` and `reconnaissance.md`)
- **Star count** determines ranking position in StarRank tables
- **Recent updates** automatically appear in exhibition timeline
- Tools are grouped by functional domain, not technology stack

## Development Workflows

### When Adding/Updating Tool Profiles

1. **Preserve auto-generated sections**: Never edit content between `<!--auto_...-->` markers
2. **Follow template structure**: Maintain header, features, use cases, updates sections
3. **Link consistency**: Use `[name](detail/name.md)` for internal links
4. **Update allprojects.md**: If adding new tool, add entry to `allprojects.md` index
5. **Badge format**: Language badge uses format `![Language](https://img.shields.io/badge/Language-GoLang-blue)`
6. **Version updates**: Record in "最近更新" section with date and version number

### When Updating README or Category Pages

1. **Exhibition sections** have auto-generated markers - content between markers may be updated by tools
2. **Manual sections** (descriptions, category definitions) can be freely edited
3. **Cross-references** should link to both `detail/*.md` and category pages
4. **Ordered by star count**: StarRank and category rankings use GitHub star metrics

### When Adding New Category

1. Create new `category-name.md` file with standard heading structure
2. Add link to category in README.md's section 7 (分类)
3. Create corresponding detail entries linking to new category
4. Reference in `allprojects.md` table of contents

## Integration Points & External Dependencies

### External Data Sources

- **GitHub API**: Pulls star counts for StarRank tables
- **Tool repositories**: Links to official GitHub/GitLab projects
- **Exhibition events**: References KCon conference selected tools (2021-2024)

### Content Relationships

- **Tool→Category**: Each tool appears in 1+ category pages
- **Tool→Exhibition**: New tools featured in README exhibition tables
- **Category→README**: All categories referenced from README section 7
- **allprojects.md**: Acts as master index, referenced for overall statistics

## Common Commands & Operations

When working with this repository:

```bash
# Search for a tool across categories and detail files
grep -r "tool-name" detail/ *.md

# Find all tools in a specific category
grep -r "tool-name" reconnaissance.md party_a.md

# Check links are valid (detail files exist)
find detail/ -name "*.md" | sort

# Count total tools
wc -l detail/*.md | tail -1
```

## Important Notes for Agents

1. **Language**: Content is primarily in Simplified Chinese. Maintain consistency.
2. **Auto-generation**: Some sections are auto-generated by upstream processes - mark clearly and don't break markers.
3. **Tool profiles**: Are documentation, not source code. Focus on clarity, accuracy, and completeness.
4. **Standardization**: New tools should follow existing profile structure exactly for consistency.
5. **Links**: Always verify cross-references work (tool links to categories, categories link back).
6. **No build process**: This is a pure documentation repository - changes take effect immediately on git push.
