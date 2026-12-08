# Refactoring the Technical Documentation — Command Reference

Commands are intended to be executed from the repository root, with the project's Python environment activated where required. Example paths and search patterns should be adapted to the files being refactored.

### B.1. Filesystem operations

| Command | Description |
| --- | --- |
| `mkdir -p docs/guides/troubleshooting docs/guides/command-reference` | Create the documentation subdirectories if they do not exist. |
| `ls -l docs/guides/` | Inspect the contents of the guides directory. |
| `find docs/guides -type f -name '*.md'` | Locate Markdown files recursively. |
| `find docs/guides -type f -name '*.md' \| sort` | Display Markdown files in sorted order. |
| `git mv OLD_PATH NEW_PATH` | Move or rename a tracked file and stage the change. |
| `git rm PATH` | Remove a tracked file and stage its deletion. Use only after confirming that it is redundant. |

### B.2. Searching and updating references

| Command | Description |
| --- | --- |
| `grep -Rn --include='*.md' 'old-path' docs/` | Locate references to an old path in Markdown files, including line numbers. |
| `grep -RnF --include='*.md' '#old-anchor' docs/` | Search for a literal heading anchor. |
| `grep -n -A 4 '^extra_css:' mkdocs.yml` | Inspect the stylesheet configuration and following lines. |
| `grep -n -A 8 '^markdown_extensions:' mkdocs.yml` | Inspect the Markdown extension configuration. |
| `sed 's/old-path/new-path/g' FILE` | Preview a substitution without modifying the file. |
| `sed -i.bak 's/old-path/new-path/g' FILE` | Apply a substitution on GNU sed while preserving a backup. |

Review search results before applying automated substitutions. The `sed` examples use simple placeholder strings; real paths or patterns may require escaping or a different delimiter. Inspect the resulting diff and remove backup files only after verifying the changes.

### B.3. Git diagnostics and verification

| Command | Description |
| --- | --- |
| `git status --short` | Display modified, staged, deleted and untracked files. |
| `git diff --stat` | Summarize unstaged changes to tracked files. |
| `git diff -- docs/ mkdocs.yml` | Inspect unstaged documentation and configuration changes. |
| `git diff --check` | Check unstaged changes for whitespace errors and conflict markers. |
| `git diff --cached --stat` | Summarize staged changes. |
| `git diff --cached` | Inspect staged changes. |
| `git diff --cached --check` | Check staged changes for whitespace errors and conflict markers. |

### B.4. MkDocs validation and preview

| Command | Description |
| --- | --- |
| `mkdocs --version` | Display the installed MkDocs version. |
| `python -m pip show mkdocs-material` | Inspect the installed Material theme package. |
| `mkdocs build` | Generate the static website. |
| `mkdocs build --strict` | Build the website and treat warnings as errors. |
| `mkdocs serve` | Start the local development server. |

A successful build does not guarantee that every external link, heading anchor or visual element behaves as intended. Verify these in the browser.

### B.5. Metadata and stylesheet diagnostics

| Command | Description |
| --- | --- |
| `head -n 15 FILE` | Inspect the first 15 lines of a file, including its front matter. |
| `head -n 15 FILE \| cat -A` | Reveal line endings and otherwise less visible characters. |
| `ls -l docs/stylesheets/extra.css` | Verify that the custom stylesheet exists. |

### B.6. Configuration reference

The following are configuration declarations rather than shell commands.

| Declaration | Purpose |
| --- | --- |
| `nav` | Define the website's navigation hierarchy in `mkdocs.yml`. |
| `theme.features: toc.integrate` | Integrate the page table of contents into the primary navigation sidebar. |
| `hide: [toc]` | Request that the page's table of contents be hidden through page metadata. |
| `extra_css` | Register custom stylesheets in `mkdocs.yml`. |
| `markdown_extensions: attr_list` | Enable attribute-list syntax for assigning CSS classes to Markdown elements. |
| `{: .overview-heading }` | Apply the custom CSS class to a Markdown paragraph when `attr_list` is enabled. |
| `.md-typeset .overview-heading` | Scope custom styling to Material's typeset content. |
| `var(--md-default-fg-color)` | Use the theme's foreground colour variable. |

The `theme.features` and `markdown_extensions` entries above refer to YAML list items, not literal scalar declarations. Add them to the existing lists rather than creating duplicate configuration keys.

### B.7. CSS properties

| Property | Purpose |
| --- | --- |
| `color` | Set the text colour. |
| `font-size` | Set the font size. |
| `font-weight` | Control the weight of the text. |
| `line-height` | Control the height of each line of text. |
| `letter-spacing` | Adjust spacing between characters. |
| `margin` | Control spacing outside an element. |
| `padding` | Control spacing inside an element. |
| `border-top` | Define the upper border, useful for horizontal separators. |

Use the browser's developer tools to inspect applied CSS rules, computed values and the box model. Verify the appearance under both light and dark colour schemes.

This article accompanies the blog post [Refactoring the Technical Documentation](../../blog/posts/refactoring-the-technical-documentation.md)