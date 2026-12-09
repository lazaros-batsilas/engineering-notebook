---
date: 2026-12-08 20:00:00
categories:
  - MkDocs
  - Navigation
  - Learning Journey
---

# Simplifying the Previous Solution

In a [previous post](refactoring-the-technical-documentation.md), I outlined how I addressed the issue of the redundant table of contents on the Technical Documentation landing page. In short, I replaced Markdown headings with ordinary text and used custom CSS to preserve their visual appearance.

It turns out that this workaround is unnecessary. The original Markdown headings can be retained without defining custom CSS styles.

<!-- more -->

Instead, two configuration changes are required.

First, the front matter of the landing page (`guides/index.md`) must include the following declaration:

```yaml
---
hide:
  - toc
---
```

Second, the `toc.integrate` feature must be removed from the `theme.features` section of `mkdocs.yml`.

One possible reason for the original oversight is that YAML front matter must appear at the very beginning of a Markdown file, before any headings or other content.

This approach suppresses the table of contents on the landing page while retaining the primary navigation sidebar and preserving the semantic structure of the document.

The lesson here is that a better understanding of the available configuration options can eliminate unnecessary customization and reduce maintenance overhead.

## Supplementary Documentation

This is the knowledge check for the previous post.

- [Refactoring the Technical Documentation - Knowledge Check](../../knowledge-checks/refactoring-the-technical-documentation-knowledge-check.md)