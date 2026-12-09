---
description: Assess your understanding of documentation architecture, cross-references, navigation configuration, semantic headings, CSS customization and refactoring validation.
---

# Refactoring Technical Documentation – Knowledge Check

This knowledge check accompanies the following blog posts:

- [Refactoring the Technical Documentation](../blog/posts/refactoring-the-technical-documentation.md)
- [Simplifying the Previous Solution](../blog/posts/simplifying-the-previous-solution.md)

## A. Conceptual Understanding

### A.1. Documentation Architecture

Explain the respective purposes of the following documentation categories:

- Blog posts.
- Technical guides.
- Troubleshooting articles.
- Command references.
- Knowledge checks.

Why might a technical topic not require a standalone technical guide?

??? success "Answer"

    | Category | Purpose |
    | --- | --- |
    | Blog posts | Present the learning journey, decisions, experiences and lessons learned |
    | Technical guides | Explore technical concepts and implementation details in greater depth |
    | Troubleshooting articles | Present problems, diagnostic procedures, solutions and verification steps |
    | Command references | Provide an organized reference to relevant commands and configuration declarations |
    | Knowledge checks | Assess understanding, retention and practical competence |

    Some topics are sufficiently narrow to be explained comprehensively within the blog post itself.

    Creating a separate technical guide in such cases may introduce unnecessary duplication.

    Documentation categories should serve distinct purposes rather than exist merely for structural consistency.

### A.2. Navigation Sidebar and Table of Contents

Explain the difference between the primary navigation sidebar and the page-specific table of contents in Material for MkDocs.

Why might displaying both elements be undesirable on a documentation landing page?

??? success "Answer"

    The primary navigation sidebar reflects the website hierarchy defined in the `nav` section of `mkdocs.yml`.

    The table of contents reflects the heading structure of the currently displayed page.

    On a documentation landing page, headings may correspond directly to categories already present in the primary navigation sidebar.

    Displaying both elements may therefore introduce redundant navigation information.

    On detailed technical articles, however, the table of contents remains useful for navigating individual sections.

    The appropriate solution is to control the visibility of the table of contents at the page level.

### A.3. Semantic Structure and Visual Presentation

Compare the following Markdown declarations:

    ### Connecting GitHub to ChatGPT

and:

    Connecting GitHub to ChatGPT
    {: .overview-heading }

Assume that the second declaration is styled to resemble the first.

Are the two declarations functionally equivalent?

??? success "Answer"

    No.

    The first declaration produces a semantic third-level HTML heading, normally an `h3` element.

    The second produces a paragraph with a custom CSS class, assuming that `attr_list` is enabled.

    Although the two elements may look similar, they have different semantic meanings.

    Semantic headings provide:

    - Document hierarchy.
    - Automatically generated heading anchors.
    - Table-of-contents entries, subject to configuration.
    - Structural information for assistive technologies.

    CSS changes visual presentation but does not automatically convert a paragraph into a semantic heading.

    Visual equivalence does not imply semantic equivalence.

### A.4. Configuration versus Customization

The original solution to the redundant table of contents involved replacing Markdown headings with styled paragraphs.

The subsequent solution retained the headings and used native Material for MkDocs configuration.

Why is the subsequent solution preferable?

??? success "Answer"

    The native configuration solution:

    - Preserves semantic heading structure.
    - Retains automatically generated heading anchors.
    - Avoids unnecessary CSS declarations.
    - Reduces maintenance overhead.
    - Preserves compatibility with theme updates.
    - Addresses the actual configuration problem.

    The original solution addressed the visible symptom by changing the document structure.

    The subsequent solution addressed the underlying navigation configuration.

    Custom CSS remains useful when native configuration cannot provide the desired presentation.

    However, supported configuration options should generally be investigated before introducing a workaround.

## B. Command Knowledge

### B.1. Inspecting Documentation Structure

Provide commands to:

1. Create the troubleshooting and command reference directories, if they do not already exist.
2. Recursively list all Markdown files within `docs/guides/` in alphabetical order.
3. Move a tracked Markdown file to a new location while staging the change.

??? success "Answer"

    ```bash
    mkdir -p docs/guides/troubleshooting docs/guides/command-reference

    find docs/guides -type f -name '*.md' | sort

    git mv OLD_PATH NEW_PATH
    ```

    The `mkdir -p` command creates missing parent directories and does not report an error if the requested directories already exist.

    The `find` command recursively locates regular files whose names match the supplied pattern.

    The pipe passes the resulting paths to `sort`.

    The `git mv` command moves the tracked file and updates the staging area.

    It does not automatically update Markdown cross-references or MkDocs navigation entries.

### B.2. Inspecting Configuration Sections

Explain the behaviour of the following command:

```bash
grep -n -A 8 '^markdown_extensions:' mkdocs.yml
```

Adapt it to inspect the `extra_css` section and the following four lines.

??? success "Answer"

    | Component | Purpose |
    | --- | --- |
    | `-n` | Display line numbers |
    | `-A 8` | Display eight lines of context after each matching line |
    | `^` | Match the beginning of a line |
    | `markdown_extensions:` | Identify the configuration key |
    | `mkdocs.yml` | File being searched |

    The adapted command is:

    ```bash
    grep -n -A 4 '^extra_css:' mkdocs.yml
    ```

    These commands provide a convenient way to inspect portions of a configuration file.

    However, grep does not understand YAML structure.

    A fixed number of context lines may omit part of a configuration section or include unrelated configuration entries.

## C. Output Interpretation

### C.1. Interpreting Staged and Unstaged Changes

Consider the following illustrative output:

```text
R  docs/guides/old-reference.md -> docs/guides/command-reference/example-commands.md
 M mkdocs.yml
?? docs/guides/troubleshooting/example-troubleshooting.md
```

The output was generated using:

```bash
git status --short
```

Explain the state of each file.

Would an ordinary `git diff` display all these changes?

??? success "Answer"

    | Status | Interpretation |
    | --- | --- |
    | `R` in the first column | A file rename has been staged |
    | `M` in the second column | The configuration file contains unstaged modifications |
    | `??` | The troubleshooting article is untracked |

    The first column describes changes in the staging area relative to HEAD.

    The second column describes changes in the working tree relative to the staging area.

    Ordinary git diff displays unstaged changes to tracked files.

    It would therefore display the modifications to `mkdocs.yml`, but not the staged rename or the contents of the untracked article.

    Inspect staged changes using:

    ```bash
    git diff --cached
    ```

    Inspect untracked files separately before staging them.

### C.2. Understanding a CSS Declaration

Consider the following CSS declaration:

```css
.md-typeset .overview-heading {
    color: var(--md-default-fg-color);
    margin: 1.6em 0 0.8em;
    font-size: 1.25em;
    font-weight: 400;
    line-height: 1.5;
    letter-spacing: -0.01em;
}
```

Explain:

1. Which elements the selector targets.
2. Why a theme colour variable is used.
3. How the three margin values are interpreted.
4. Whether this declaration changes the semantic meaning of the selected elements.

??? success "Answer"

    **Selector**

    The selector targets elements with the `overview-heading` class that are descendants of an element with the `md-typeset` class.

    This scopes the styling to the relevant typeset content areas.

    **Colour**

    The CSS variable `--md-default-fg-color` uses the theme's foreground colour.

    This helps preserve compatibility with different colour schemes rather than imposing a fixed colour.

    **Margins**

    The three-value margin declaration specifies:

    - Top margin: `1.6em`.
    - Left and right margins: `0`.
    - Bottom margin: `0.8em`.

    **Semantic meaning**

    The declaration modifies visual presentation only.

    A paragraph remains a paragraph even when styled to resemble a heading.

## D. Practical Application

### D.1. Restructuring a Technical Topic

A technical topic currently consists of a blog post and a technical guide.

The guide contains conceptual explanations, troubleshooting scenarios and a lengthy command reference.

Restructure the documentation according to the conventions of the Engineering Notebook.

Use `example-topic` as the filename prefix.

??? success "Answer"

    The resulting structure would be:

    ```text
    docs/
    ├── blog/
    │   └── posts/
    │       └── example-topic.md
    ├── guides/
    │   ├── example-topic.md
    │   ├── troubleshooting/
    │   │   └── example-topic-troubleshooting.md
    │   └── command-reference/
    │       └── example-topic-commands.md
    └── knowledge-checks/
        └── example-topic-knowledge-check.md
    ```

    Retain the conceptual explanations in the technical guide.

    Move diagnostic scenarios to the troubleshooting article.

    Move command tables to the command reference.

    Create a separate knowledge check containing meaningful assessment questions.

    Establish appropriate cross-references:

    - The blog post links to the supplementary documents.
    - The supplementary documents link back to the blog post.
    - The technical guide links to the knowledge check.

    Knowledge checks remain independent of the Technical Documentation section.

    Update the navigation configuration and relevant landing pages.

    Finally, verify the resulting structure and links.

### D.2. Updating Cross-References After Moving a File

Consider the following original documentation structure:

```text
docs/
├── blog/
│   └── posts/
│       └── example.md
└── guides/
    ├── python-virtual-environments.md
    └── example-commands.md
```

The command reference contains the following link:

```markdown
[Appendix A](python-virtual-environments.md#appendix-a)
```

The blog post contains:

```markdown
[Command Reference](../../guides/example-commands.md)
```

Move the command reference to:

```text
docs/guides/command-reference/example-commands.md
```

Update both Markdown links and provide the new path for the corresponding `nav` entry.

??? success "Answer"

    Move the tracked file:

    ```bash
    git mv docs/guides/example-commands.md docs/guides/command-reference/example-commands.md
    ```

    **Link within the moved command reference**

    ```markdown
    [Appendix A](../python-virtual-environments.md#appendix-a)
    ```

    The command reference is now one directory level below the technical guide.

    **Link within the blog post**

    ```markdown
    [Command Reference](../../guides/command-reference/example-commands.md)
    ```

    **Navigation entry**

    ```yaml
    - Command Reference: guides/command-reference/example-commands.md
    ```

    Markdown links are relative to the location of the source Markdown file.

    Navigation paths are relative to the documentation directory.

    The heading anchor remains unchanged because the target heading has not been modified.

    Verify the resulting links with a strict build and browser inspection.

### D.3. Suppressing the Table of Contents on a Landing Page

The Technical Documentation landing page displays redundant navigation information.

Configure the website so that:

- The primary navigation sidebar remains visible.
- The landing page's table of contents is hidden.
- Markdown headings remain intact.
- Other technical articles can retain their tables of contents.
- No custom heading styles are required.

??? success "Answer"

    Add the following front matter at the very beginning of `docs/guides/index.md`:

    ```yaml
    ---
    hide:
      - toc
    ---
    ```

    If the file already contains front matter, merge the declaration into the existing metadata.

    Remove `toc.integrate` from the `theme.features` list in `mkdocs.yml`, if present.

    Retain ordinary Markdown headings:

    ```markdown
    ### Connecting GitHub to ChatGPT
    ```

    There is no need to replace headings with styled paragraphs.

    Remove obsolete custom heading declarations only after confirming that they are not used elsewhere.

    Validate the configuration:

    ```bash
    mkdocs build --strict
    mkdocs serve
    ```

    Verify that:

    - The landing page retains its primary navigation sidebar.
    - Its separate table of contents is hidden.
    - Other technical articles retain their expected navigation behaviour.
    - The semantic heading structure remains intact.

## E. Troubleshooting

### E.1. A Heading Link No Longer Works

A Markdown link opens the correct technical guide but fails to navigate to the intended appendix.

The link contains the following fragment:

```text
#appendix-a-python-interpreter-and-prefix-comparison-tables
```

How would you diagnose and resolve the problem?

??? success "Answer"

    **Possible causes**

    - The target heading has been renamed.
    - The target heading has been removed.
    - The heading has been replaced with a styled paragraph.
    - The generated heading identifier differs from the expected fragment.

    **Diagnosis**

    Search for references to the original anchor:

    ```bash
    grep -RnF --include='*.md' '#appendix-a-python-interpreter-and-prefix-comparison-tables' docs/
    ```

    Inspect the target Markdown document.

    Start the development server:

    ```bash
    mkdocs serve
    ```

    Use the browser's developer tools to inspect the rendered heading and its `id` attribute.

    **Resolution**

    Update the link fragment to match the actual heading identifier.

    If the semantic heading was removed unintentionally, restore it.

    **Verification**

    ```bash
    mkdocs build --strict
    ```

    Manually follow the link in the browser.

    Anchor validation depends on the MkDocs version and validation configuration, so a successful build alone may not establish that the fragment works correctly.

### E.2. Page-Specific Configuration Is Ignored

The landing page contains the following Markdown:

```markdown
# Technical Documentation

---
hide:
  - toc
---

Welcome to the technical documentation.
```

The table of contents remains visible.

Identify the problem and describe the necessary corrections.

??? success "Answer"

    The YAML front matter appears after the main heading.

    Front matter must be placed at the beginning of the Markdown document, before ordinary page content.

    Correct the document:

    ```markdown
    ---
    hide:
      - toc
    ---

    # Technical Documentation

    Welcome to the technical documentation.
    ```

    Also inspect `mkdocs.yml` and ensure that `toc.integrate` is not enabled for the intended navigation configuration.

    Rebuild and preview the website:

    ```bash
    mkdocs build --strict
    mkdocs serve
    ```

    If the problem persists, inspect the beginning of the source file:

    ```bash
    head -n 15 docs/guides/index.md | cat -A
    ```

    Check for unexpected characters, escaped delimiters or incorrectly formatted metadata.

    Do not introduce a CSS workaround before verifying that the native configuration is correctly declared.

### E.3. Custom CSS Is Not Applied

A Markdown paragraph contains:

```markdown
Connecting GitHub to ChatGPT
{: .overview-heading }
```

However, it appears as ordinary unstyled text.

How would you investigate the problem?

??? success "Answer"

    **1. Verify the stylesheet location**

    ```bash
    ls -l docs/stylesheets/extra.css
    ```

    **2. Verify stylesheet registration**

    ```yaml
    extra_css:
      - stylesheets/extra.css
    ```

    The stylesheet path is relative to the documentation directory.

    **3. Verify the Markdown extension**

    ```yaml
    markdown_extensions:
      - attr_list
    ```

    Merge the declaration into the existing extension list.

    **4. Verify the CSS selector**

    Confirm that the class name used in the Markdown matches the CSS declaration:

    ```css
    .md-typeset .overview-heading {
        font-size: 1.25em;
    }
    ```

    **5. Inspect the rendered page**

    Use the browser's developer tools to determine:

    - Whether the paragraph has the expected CSS class.
    - Whether the stylesheet has been loaded.
    - Whether another CSS rule overrides the declaration.
    - Which computed styles are applied.

    **6. Verify the result**

    Inspect the page in both light and dark modes.

    If the styling was introduced solely to suppress the table of contents, reconsider whether the custom declaration is necessary at all.

    Native page-level configuration may provide a simpler solution.
