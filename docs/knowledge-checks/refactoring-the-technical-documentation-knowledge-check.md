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

    Replacing Markdown headings with styled paragraphs achieves the desired visual result but introduces unnecessary architectural compromises:

    - Semantic structure: The document loses its meaningful heading hierarchy.
    - Accessibility: Screen readers can no longer use those headings for navigation.
    - Maintainability: Custom CSS and formatting introduce unnecessary complexity.
    - Consistency: The landing page deviates from the standard Markdown structure used throughout the project.
    - Navigation: Automatically generated heading anchors are lost.
    
    A better approach is to retain the Markdown headings and suppress the table of contents through the Material for MkDocs page-level front matter:


### A.2. Documentation boundaries

A guide contains only links to troubleshooting and command reference articles. Evaluate whether removing it improves the architecture.

??? success "Answer"

    Removing the guide improves the architecture if it contains no substantive content and serves only as an intermediary between the blog post and its supporting documentation.

    The troubleshooting and command reference articles can be linked directly from the corresponding blog post and registered independently in the navigation structure.

    This approach offers several advantages:

    - Reduced redundancy: Eliminates pages that provide no additional information.
    - Simplified navigation: Reduces unnecessary intermediate steps.
    - Improved maintainability: Reduces the number of files and links that must be maintained.
    - Clearer separation of responsibilities: Each document type serves a distinct purpose.
    
    However, retaining the guide may be justified if it provides meaningful context or serves as a useful landing page for several related resources.

## C. Output Interpretation

### C.1. Moved references

Compare 

- `[Appendix A](virtual-environments-beyond-the-activation-command-guide.md#appendix-a)`
- `[Appendix A](../virtual-environments-beyond-the-activation-command-guide.md#appendix-a)` 

Explain what must be verified.

??? success "Answer"

    Both links reference the same filename and heading anchor but differ in their relative paths:

    - The first link assumes that the target file is located in the same directory as the source Markdown file.
    - The second link assumes that the target file is located in the parent directory of the source Markdown file.

    The following must be verified:

    1. The location of the source Markdown file.
    2. The location of the target Markdown file relative to the source file.
    3. The exact filename, including capitalization.
    4. Whether `#appendix-a` matches the anchor generated for the corresponding heading.

    Finally, run `mkdocs build --strict` and verify that the link works on the generated website.

### C.2. Reference relocation

Compare 

- `[Command Reference](../../guides/example-commands.md)`
- `[Command Reference](../../guides/command-reference/example-commands.md)`

What changed, and why is a successful build insufficient to prove the link is semantically correct?

??? success "Answer"

    The second link introduces the `command-reference/` subdirectory into the target path, reflecting a reorganization of the documentation structure.

    A successful build is insufficient to prove that the link is semantically correct. Although the target file may exist and the link may resolve successfully, it could point to an outdated, duplicated or unrelated document.

    The following must be verified:

    1. The relative path resolves to the intended file.
    2. The target document corresponds to the topic of the source document.
    3. The target document is the current and authoritative version of the command reference.
    4. The link text accurately describes the target content.


## D. Practical Application

### D.1. Native configuration

Replace a CSS-based TOC workaround with native Material configuration while preserving headings.

??? success "Answer"

    1. Replace the styled paragraphs with standard Markdown headings, preserving the original heading hierarchy.
    2. Add the following front matter at the very beginning of the landing page. This step is necessary only for pages on which the table of contents should be hidden.

    ```yaml
    ---
    hide:
      - toc
    ---
    ```

    3. Ensure that `toc.integrate` is not enabled under `theme.features` in `mkdocs.yml`.
    4. Remove any custom CSS rules introduced exclusively for the TOC workaround.
    5. Run `mkdocs build --strict` to validate the configuration.
    6. Run `mkdocs serve` and verify that the headings are displayed correctly while the table of contents remains hidden.

    This approach preserves the semantic structure of the document while delegating presentation and navigation behaviour to Material for MkDocs' native configuration.

### D.2. Refactoring audit

Design a migration checklist for moving troubleshooting and command reference files without breaking navigation.

??? success "Answer"

    1. Identify the files to be relocated and their intended destination directories. Identify all links to and from affected files.
    2. Move the files using `git mv` to their respective destination directories:
        - `docs/guides/troubleshooting/`
        - `docs/guides/command-reference/`
    3. Update links:
        - incoming relative links to the relocated files.
        - outgoing relative links within the relocated files, accounting for their new directory depth.
        - navigation entries in `mkdocs.yml`.
        - heading anchors and cross-references remain valid.
    4. Use `grep` to identify any remaining references to obsolete paths.
    5. Run `mkdocs build --strict` to detect structural and configuration errors.
    6. Run `mkdocs serve` and manually verify:
        - Navigation hierarchy
        - Internal links
        - Heading anchors
        - Semantic correctness of link destinations
    7. Review the changes using `git status`, `git diff` and `git diff --cached` and stage any remaining changes and commit the migration as a single logical change.

## E. Troubleshooting

### E.1. TOC still visible

A page declares `hide: [toc]` but the headings still appear in the sidebar. Diagnose the configuration layers.

??? success "Answer"

    The problem may arise from a conflict between page-level and theme-level configuration.

    1. **Page-level configuration:** Verify that the following front matter appears at the very beginning of the Markdown file and is correctly formatted:

        ```yaml
        ---
        hide:
        - toc
        ---
        ```

    2. **Theme-level configuration:** Inspect `theme.features` in `mkdocs.yml`. If `toc.integrate` is enabled, the table of contents is integrated into the primary navigation sidebar. Disable this feature to allow independent control of the table of contents.

    3. **Navigation configuration:** Verify whether the visible entries are generated from the page's headings or explicitly registered as navigation entries in `mkdocs.yml`. The `hide: [toc]` declaration does not hide primary navigation entries.

    4. **Custom styling and templates:** Inspect any custom CSS or theme overrides that may interfere with Material's native behaviour.

    5. **Validation:** Run `mkdocs build --strict` and `mkdocs serve` to verify that the intended configuration is applied.