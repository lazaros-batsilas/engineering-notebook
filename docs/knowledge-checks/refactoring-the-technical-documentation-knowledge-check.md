---
description: Assess your understanding of documentation architecture, cross-references, navigation configuration, semantic headings, CSS customization and refactoring validation.
---

# Refactoring Technical Documentation – Knowledge Check

This knowledge check accompanies the following blog posts:

- [Refactoring the Technical Documentation](../blog/posts/refactoring-the-technical-documentation.md)
- [Simplifying the Previous Solution](../blog/posts/simplifying-the-previous-solution.md)

## A. Conceptual Understanding

### A.1. Semantic structure

A landing page replaces all headings with styled paragraphs to suppress the table of contents. Evaluate the architectural trade-off.

??? success "Answer"

    This sacrifices semantic heading structure, accessibility and anchors to solve a presentation issue. Prefer native page-level TOC hiding and preserve headings.

### A.2. Documentation boundaries

A guide contains only links to troubleshooting and command reference articles. Evaluate whether removing it improves the architecture.

??? success "Answer"

    Removal may reduce duplication if the blog and landing page provide direct links. Preserve discoverability and update nav and incoming links.

## C. Output Interpretation

### C.1. Moved references

Compare `[Appendix A](virtual-environments-beyond-the-activation-command-guide.md#appendix-a)` with `[Appendix A](../virtual-environments-beyond-the-activation-command-guide.md#appendix-a)` after moving the linking file into a subdirectory. Explain what must be verified.

??? success "Answer"

    The second path traverses one parent directory; it is appropriate if the target stayed in the original directory. Verify the file and anchor.

### C.2. Reference relocation

Compare `[Command Reference](../../guides/example-commands.md)` and `[Command Reference](../../guides/command-reference/example-commands.md)`. What changed, and why is a successful build insufficient to prove the link is semantically correct?

??? success "Answer"

    The target moved into a dedicated subdirectory. Verify the destination is the intended article, not merely an existing file. These paths are illustrative.

## D. Practical Application

### D.1. Native configuration

Replace a CSS-based TOC workaround with native Material configuration while preserving headings.

??? success "Answer"

    Place YAML front matter at the very beginning of the landing page with `hide: [toc]`. Remove `toc.integrate` if a separate TOC is intended elsewhere. Remove obsolete CSS only after checking other uses.

### D.2. Refactoring audit

Design a migration checklist for moving troubleshooting and command reference files without breaking navigation.

??? success "Answer"

    Inventory incoming links, move files, update relative links and nav, search old paths, inspect git diff, run strict build and test rendered navigation and anchors.

## E. Troubleshooting

### E.1. TOC still visible

A page declares hide: [toc] but the headings still appear in the sidebar. Diagnose the configuration layers.

??? success "Answer"

    Check front matter begins on the first line and parses correctly; inspect `toc.integrate`, theme configuration and whether the displayed list is navigation rather than a separate TOC. Verify the rebuilt page.
