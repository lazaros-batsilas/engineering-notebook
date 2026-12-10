# Refactoring the Technical Documentation — Troubleshooting

### A.1. Broken links after moving documentation files

**Scenario:** After reorganizing the documentation, links still point to the original file locations.

Search for references to the old location:

```bash
grep -Rn --include='*.md' 'old-path' docs/
```

The flag -R indicates recursive search while the -n flag displays line numbers.

Inspect the changes and validate the documentation:

```bash
git diff -- docs/ mkdocs.yml
mkdocs build --strict
```
The two dashes `--`	separates command options and revision arguments from file paths.

Update relative links according to the location of the Markdown file containing each link. Also update entries in `mkdocs.yml` if the referenced files have moved.

### A.2. Links to specific headings no longer work

**Scenario:** A link opens the correct page but does not navigate to the intended section.

A Markdown link can include a heading anchor:

```markdown
[Appendix A](../virtual-environments-beyond-the-activation-command-guide.md#appendix-a-python-interpreter-and-prefix-comparison-tables)
```

Check whether the heading has been renamed or removed. Search for references to its original anchor:

```bash
grep -RnF --include='*.md' '#appendix-a-python-interpreter-and-prefix-comparison-tables' docs/
```

Run `mkdocs build --strict` and inspect the rendered heading's `id` attribute using the browser's developer tools. Anchor validation depends on the MkDocs version and validation configuration. Manually verify the link in the browser as well.

### A.3. A document is missing from the navigation sidebar

**Scenario:** A troubleshooting or command reference article exists but does not appear in the expected navigation group.

Verify the file location and inspect the navigation configuration. The command below lists all markdown files.

```bash
find docs/guides -type f -name '*.md' | sort
git diff -- mkdocs.yml
```

Check the corresponding `nav` entry in `mkdocs.yml`. Navigation paths are relative to the documentation directory, normally `docs/`. Verify indentation and filenames. A Markdown link on the overview page does not automatically add an entry to an explicitly configured navigation hierarchy.

```bash
mkdocs build --strict
```

### A.4. Duplicate navigation entries on the overview page

**Scenario:** The Technical Documentation landing page displays both its heading-based table of contents and the configured navigation hierarchy.

!!! note "Simplified Solution"
    The workaround described in this section is no longer necessary.
    A simpler solution using native Material for MkDocs configuration
    is presented in [Simplifying the Previous Solution](../../blog/posts/simplifying-the-previous-solution.md).
    The original approach is retained for educational purposes.

Material for MkDocs generates these elements independently. The `toc.integrate` feature merges the table of contents into the primary sidebar, but in the configuration used in this project, combining it with the page-level `hide: [toc]` setting did not remove the redundant entries.

One workaround is to replace the overview headings with styled paragraphs:

```markdown
Connecting GitHub to ChatGPT
{: .overview-heading }
```

Ensure that `attr_list` is enabled and the custom stylesheet is registered. This prevents the paragraphs from generating heading-based table-of-contents entries. The trade-off is that the paragraphs no longer provide semantic heading structure for assistive technologies.

### A.5. Custom CSS is not applied

**Scenario:** The overview titles appear as ordinary paragraphs instead of styled headings.

Verify the stylesheet location and configuration:

```bash
ls -l docs/stylesheets/extra.css
grep -n -A 4 '^extra_css:' mkdocs.yml
grep -n -A 8 '^markdown_extensions:' mkdocs.yml
```
The grep commands displays line numbers as well as context after the match (4 or 8 lines) and searches for the string in the beginning of each line.

Check that `extra_css` contains `stylesheets/extra.css` and that `attr_list` is enabled. Confirm that the Markdown class name matches the CSS selector.

Use the browser's developer tools to inspect the rendered paragraph. Verify that it has the `overview-heading` class and that the stylesheet is loaded. If necessary, reload the page without using the browser cache.

### A.6. Custom styling differs from the original heading

**Scenario:** The font, colour or spacing of a styled paragraph differs from a regular Markdown heading.

Inspect both elements in the browser's developer tools. Compare their computed `font-size`, `font-weight`, `line-height`, `letter-spacing`, `color` and margins.

Check whether Material's default rules override the custom declaration. A scoped selector such as `.md-typeset .overview-heading` provides greater specificity than `.overview-heading` alone.

Use theme colour variables rather than hardcoded colours where possible, and verify the result in both light and dark modes. If spacing remains excessive, inspect the margins of adjacent lists and paragraphs as well.

### A.7. Blog post metadata cannot be read

**Scenario:** MkDocs reports `Expected metadata to be defined but found nothing` when reading a blog post.

Inspect the beginning of the file:

```bash
head -n 15 docs/blog/posts/refactoring-the-technical-documentation.md
head -n 15 docs/blog/posts/refactoring-the-technical-documentation.md | cat -A
```
cat -A displays all content.

Ensure that the file begins with valid YAML front matter, without escaped delimiters, a surrounding code fence or unexpected characters before the opening `---`.

```yaml
---
date: 2026-12-08
categories:
  - Architecture
  - Navigation
  - CSS
---
```

Rebuild the site after correcting the metadata:

```bash
mkdocs build --strict
```

### A.8. Verifying the refactoring before committing

**Scenario:** Numerous files have been moved, edited or deleted, making unintended changes difficult to identify.

```bash
git status --short
git diff --stat
git diff --check
git diff -- docs/ mkdocs.yml
git diff --cached --stat
git diff --cached --check
mkdocs build --strict
```

Review untracked files separately, since ordinary `git diff` does not display their contents. Start the development server and verify the overview page, navigation hierarchy, cross-references and custom styling in the browser.

```bash
mkdocs serve
```

This article accompanies the blog post [Refactoring the Technical Documentation](../../blog/posts/refactoring-the-technical-documentation.md)