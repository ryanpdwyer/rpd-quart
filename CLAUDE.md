# CLAUDE.md - AI Assistant Guide for rpd-quart

## Project Overview

This is a **Quarto website project** - a static site built using [Quarto](https://quarto.org/), an open-source scientific and technical publishing system. The project generates a static HTML website from Quarto Markdown (`.qmd`) files.

## Repository Structure

```
rpd-quart/
├── _quarto.yml      # Main Quarto configuration file
├── index.qmd        # Homepage content
├── about.qmd        # About page content
├── styles.css       # Custom CSS styles
└── CLAUDE.md        # This file
```

### Key Files

| File | Purpose |
|------|---------|
| `_quarto.yml` | Project configuration: site title, navigation, theme, output format |
| `*.qmd` | Content files written in Quarto Markdown |
| `styles.css` | Custom CSS overrides for the theme |

## Technology Stack

- **Quarto** - Static site generator for Markdown-based content
- **HTML Theme** - Cosmo (Bootstrap-based theme)
- **No package manager** - Pure Quarto project with no npm/pip dependencies

## Development Workflow

### Prerequisites

Install Quarto from https://quarto.org/docs/get-started/

### Common Commands

```bash
# Preview the site locally with live reload
quarto preview

# Build the site for production (outputs to _site/ directory)
quarto render

# Check Quarto installation
quarto check
```

### Adding New Pages

1. Create a new `.qmd` file in the root directory
2. Add YAML frontmatter with at least a `title` field
3. Add the page to the navigation in `_quarto.yml` under `website.navbar.left`

Example new page:
```markdown
---
title: "New Page Title"
---

Content goes here in Markdown format.
```

## Content Guidelines

### Quarto Markdown (.qmd) Files

- Use standard Markdown syntax
- YAML frontmatter goes between `---` delimiters at the top
- Support for code blocks, equations (LaTeX), figures, and cross-references
- See https://quarto.org/docs/authoring/markdown-basics.html

### Configuration (_quarto.yml)

The main configuration file controls:
- `project.type` - Set to "website" for this project
- `website.title` - Site title shown in navigation
- `website.navbar` - Navigation menu structure
- `format.html.theme` - Visual theme (currently "cosmo")
- `format.html.toc` - Table of contents enabled for pages

## Build Output

When running `quarto render`:
- Output goes to `_site/` directory (auto-generated, should be in .gitignore)
- Generates static HTML, CSS, and JS files
- Ready for deployment to any static hosting (GitHub Pages, Netlify, etc.)

## Conventions

### File Naming
- Use lowercase with hyphens for `.qmd` files (e.g., `my-new-page.qmd`)
- Keep file names short and descriptive

### Git Workflow
- Commit `.qmd` content files and configuration
- Do not commit the `_site/` build output directory
- Do not commit `.quarto/` cache directory

### Code Style
- Use 2-space indentation in YAML files
- Keep YAML configuration clean and well-commented

## Useful Quarto Resources

- [Quarto Documentation](https://quarto.org/docs/)
- [Website Projects](https://quarto.org/docs/websites/)
- [HTML Themes](https://quarto.org/docs/output-formats/html-themes.html)
- [YAML Options Reference](https://quarto.org/docs/reference/projects/websites.html)
