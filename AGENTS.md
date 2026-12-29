# AGENTS.md - Jeapo's Blog

This is a **Hugo-based blog** using the PaperMod theme. It supports bilingual content (English/Chinese) with posts organized in `content/posts/`.

---

## 1. Build / Test / Deploy Commands

### Local Development

```bash
# Start Hugo dev server with drafts
hugo server -D

# Preview from a phone on the same Wi-Fi (macOS)
hugo server -D --bind 0.0.0.0 --baseURL "http://$(ipconfig getifaddr en0)"

# Production preview (without drafts)
hugo server -F
```

### Production Build

```bash
# Production build (loads config/production automatically)
hugo --gc --minify
```

### Python Scripts

```bash
# Create Python virtual environment first if needed:
python -m venv .venv
.venv/Scripts\Activate.ps1  # Windows
pip install requests pyyaml
```

### GitHub Actions

The `.github/workflows/DeployWebsite.yaml` workflow:
- Runs on push to `main` branch
- Builds with Hugo 0.173.1 + Dart Sass
- Deploys to GitHub Pages

---

## 2. Code Style Guidelines

### Hugo Templates (Go Templates)

```html
<!-- Hugo shortcode pattern -->
<div class="bilibili">
    {{- if .IsNamedParams -}}
        <iframe src="..."></iframe>
    {{- else -}}
        <iframe src="..."></iframe>
    {{- end -}}
</div>
```

- Use `{{- ` with hyphen to trim whitespace
- Named parameters: `.Get "param"` / `.IsNamedParams`
- Positional parameters: `.Get 0` / `.Get 1`

### Hugo Frontmatter (YAML)

Every content file requires this frontmatter structure:

```yaml
---
title: "Page Title"
date: 2025-01-01T12:00:00+08:00
categories: [note]
tags: []
showToc: true
TocOpen: false
draft: false
math: false
hidemeta: false
comments: true
description: "Page description."
disableHLJS: false
disableShare: false
hideSummary: false
searchHidden: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowWordCount: true
UseHugoToc: true
ShowRssButtonInSectionTermList: true
---
```

### Bilingual Content

- Chinese posts: `content/posts/note/post-name.zh.md`
- English posts: `content/posts/note/post-name.en.md`
- Use the same base filename for both versions when a translation exists. Create only one file for single-language content.
- Use the language suffix for all new content and section index files. Hugo assigns unsuffixed files to English.

### CSS Conventions

```css
/* Custom CSS extends PaperMod theme */
/* Location: assets/css/extended/ */

:root {
    --gap: 24px;
}

body {
    font-family: 'Helvetica-EN', 'Times New Roman', 'LXGW WenKai Screen', ...;
}

/* Mobile-first responsive */
@media screen and (max-width: 768px) {
    :root {
        --gap: 14px;
    }
}
```

- CSS variables for theming
- Mobile-first approach
- Use `!important` sparingly

### JavaScript Conventions

```javascript
// CommonJS module pattern
const util = require('util');
const child_process = require('child_process');

// Async/await for operations
async function executeCommand() {
    const { stdout, stderr } = await exec('hugo new posts/' + fileName);
    // ...
}

module.exports = async function(context, req) {
    await executeCommand();
};
```

- No TypeScript (plain JavaScript only for this project)
- CommonJS `require()` / `module.exports`
- No semicolons in some utility scripts
- Use `const` primarily, `let` when reassignment needed

### Python Conventions

```python
#!/usr/bin/env python3
"""Module docstring describing purpose."""
import json
import os
from datetime import datetime, timezone

def parse_entry(entry: str) -> tuple[str, str]:
    """Parse one entry into a name and value."""
    ...

if __name__ == '__main__':
    main()
```

- Python 3.11+ features
- Type hints in function signatures
- snake_case for variables and functions
- Docstrings for modules and public functions

---

## 3. Project Structure

```
D:\blog\
├── config/
│   ├── _default/          # Shared Hugo, language, markup and theme settings
│   ├── development/       # Local server overrides
│   └── production/        # Production build overrides
├── archetypes/             # Content templates
│   ├── default.md
│   └── posts.md
├── assets/
│   ├── css/               # SCSS/CSS files
│   │   └── extended/       # Custom PaperMod overrides
│   ├── code/               # Utility scripts (JS/Python)
│   └── obsidian/           # Obsidian workspace (homepage, to-do, Templater scripts, prompts); not used by Hugo
├── content/
│   ├── posts/             # Blog posts
│   │   ├── note/          # Notes category
│   │   ├── essay/         # Essays category
│   │   ├── poem/          # Poems category
│   │   └── typecho/       # Imported from Typecho
│   ├── diary/             # Diary section
│   └── letter/            # Letter section
├── layouts/
│   ├── _default/          # Base templates
│   ├── partials/          # Reusable template parts
│   └── shortcodes/        # Custom Hugo shortcodes
├── static/
│   ├── component/         # Standalone web components
│   │   ├── letter/        # Letter component
│   │   ├── tomodoro/      # Pomodoro timer
│   │   └── minesweeper/   # Minesweeper game
│   └── js/                # Global JavaScript
├── themes/                # Hugo themes (submodule)
└── i18n/                  # Translations (en.yaml, zh.yaml)
```

---

## 4. Key Conventions

### Creating New Posts

```bash
# Scaffold a post in its original language
hugo new posts/note/my-new-post.zh.md

# If an English translation exists, scaffold it with the same base filename
hugo new posts/note/my-new-post.en.md
```

### Adding Components

Components in `static/component/` are standalone web apps:
- Should be self-contained with own CSS/JS
- Accessible via URL: `/component/<component-name>/`
- Example: `/component/tomodoro/`

### CSS Customization

Override PaperMod in `assets/css/extended/custom.css`. Theme uses CSS variables defined in `themes/PaperMod/assets/css/core/theme-vars.css`.

### Shortcodes Available

| Shortcode | Usage | Description |
|-----------|-------|-------------|
| `{{< bilibili "BV号" >}}` | Video embed | Bilibili videos |
| `{{< audio >}}` | Audio player | Audio playback |
| `{{< chat >}}` | Chat component | Interactive chat |
| `{{< right >}}Text{{< /right >}}` | Right-aligned paragraph | Inline Markdown supported |

For right alignment that also displays in Obsidian, use `<p align="right">Text</p>`
or insert `archetypes/templater/right-align.md` with Templater. This uses HTML
rather than a Hugo shortcode; use HTML tags for any inline formatting.

---

## 5. Important Paths

- **Hugo config**: `config/_default/hugo.yaml` (shared settings), `config/_default/languages.yaml` (bilingual menus)
- **Custom CSS**: `assets/css/extended/custom.css`
- **Content archetypes**: `archetypes/posts.md`
- **Shortcodes**: `layouts/shortcodes/*.html`
- **GitHub workflow**: `.github/workflows/DeployWebsite.yaml`

---

## 6. Build Output

- `publishDir: "../hugo_public"` (local builds)
- GitHub Actions outputs to `./public`
- `resourceDir: "../hugo_resources"` (Hugo resources cache)

---

## 7. Environment Notes

- Hugo 0.173.1 (specified in CI)
- Dart Sass required for SCSS compilation
- Python 3.11+ for utility scripts
- No Node.js build step needed for Hugo (static CSS)
- Theme: PaperMod (submodule in `themes/PaperMod`)
