---
description: Assess your understanding of MkDocs, Material for MkDocs, website configuration, navigation, blog generation and build validation.
---

# MkDocs – Knowledge Check

This knowledge check accompanies the blog post [Building a Documentation Website with MkDocs](../blog/posts/create-website-with-mkdocs.md).

## A. Conceptual Understanding

### A.1. Static Site Generation

What is a static site generator?

What are the respective roles of MkDocs and Material for MkDocs?

Does the server hosting the generated website need to have MkDocs installed?

??? success "Answer"

    A static site generator transforms source content and configuration into static website files, such as HTML, CSS and JavaScript.

    MkDocs generates a documentation website from Markdown files and YAML configuration.

    Material for MkDocs provides a theme, enhanced navigation, visual presentation and additional functionality, including blog generation.

    The generated website can be hosted by a static web server without requiring MkDocs or Python.

### A.2. Project Architecture

Explain the purpose of each of the following project components:

    docs/
    site/
    .venv/
    mkdocs.yml
    requirements.txt
    .gitignore

Which directories should normally be excluded from version control?

??? success "Answer"

    | Component | Purpose |
    | --- | --- |
    | `docs/` | Markdown source files and static assets |
    | `site/` | Generated static website |
    | `.venv/` | Isolated Python environment |
    | `mkdocs.yml` | Website configuration |
    | `requirements.txt` | Recorded Python dependencies |
    | `.gitignore` | Rules for excluding files from Git tracking |

    The `.venv/` and `site/` directories should normally be excluded from source version control because they can be recreated.

    Changes to website content should be made in the source files rather than directly in `site/`.

### A.3. Configuration Architecture

What are the respective responsibilities of the following sections in `mkdocs.yml`?

- General settings
- `theme`
- `plugins`
- `markdown_extensions`
- `nav`

??? success "Answer"

    | Section | Responsibility |
    | --- | --- |
    | General settings | Website identity, description, URL and directory locations |
    | `theme` | Appearance and theme-specific functionality |
    | `plugins` | Additional functionality, such as search and blog generation |
    | `markdown_extensions` | Enhanced Markdown processing and formatting |
    | `nav` | Website navigation hierarchy and page ordering |

    These sections address different aspects of the website's configuration.

### A.4. Navigation Mechanisms

What is the difference between defining navigation entries in `mkdocs.yml` and introducing links within Markdown files?

Why might a documentation website deliberately use both mechanisms?

??? success "Answer"

    The `nav` section defines the website's overall navigation hierarchy, including page ordering and sidebar entries.

    Markdown links allow readers to navigate directly between related documents through their content.

    Although both mechanisms may reference the same documents, they serve different purposes.

    Using both provides structured navigation as well as contextual links between related topics.

    A Markdown file can generally be generated without being explicitly registered in `nav`, although it may not appear in the configured navigation hierarchy.

## B. Command Knowledge

### B.1. Building and Validating

Provide the commands required to:

1. Display the installed MkDocs version.
2. Build the website.
3. Build the website while treating warnings as failures.
4. Perform a strict build with additional diagnostic information.

??? success "Answer"

    ```bash
    mkdocs --version
    mkdocs build
    mkdocs build --strict
    mkdocs build --strict --verbose
    ```

    The `--strict` option treats warnings as build failures.

    The `--verbose` option provides more detailed diagnostic information.

### B.2. Serving the Website

Provide the commands required to:

1. Start the MkDocs development server using its default address.
2. Start the development server on port 8080.
3. Serve the generated `site/` directory independently of MkDocs on port 8080, restricting access to the local machine.

??? success "Answer"

    **Default development server**

    ```bash
    mkdocs serve
    ```

    Default address:

    ```text
    http://127.0.0.1:8000/
    ```

    **Alternative port**

    ```bash
    mkdocs serve -a 127.0.0.1:8080
    ```

    **Independent static file server**

    ```bash
    python3 -m http.server 8080 --bind 127.0.0.1 --directory site
    ```

    The third command serves previously generated files rather than rebuilding the website automatically.

    Stop any server already using port 8080 before starting another one on that port.

### B.3. Configuration and Reference Inspection

Which commands would you use to:

1. Inspect unstaged changes to `mkdocs.yml`.
2. Find literal references to `old-guide.md` in tracked files, including line numbers.
3. List only the tracked filenames containing those references.
4. Display the available options for `mkdocs build`.

??? success "Answer"

    ```bash
    git diff -- mkdocs.yml
    git grep -nF 'old-guide.md'
    git grep -lF 'old-guide.md'
    mkdocs build --help
    ```

    The `-F` option instructs Git to interpret the search pattern literally rather than as a regular expression.

    The `-n` option displays line numbers.

    The `-l` option displays only matching filenames.

    To inspect staged configuration changes instead, use:

    ```bash
    git diff --cached -- mkdocs.yml
    ```

## C. Output Interpretation

### C.1. Generated URL Structure

Consider the following configuration:

```yaml
docs_dir: docs
site_dir: site
use_directory_urls: true
```

The source directory contains:

```text
docs/
├── index.md
└── guides/
    └── example.md
```

Where would the corresponding HTML files normally be generated?

How would the generated guide filename change if `use_directory_urls` were set to `false`?

??? success "Answer"

    With `use_directory_urls: true`, the generated files would normally be:

    ```text
    site/
    ├── index.html
    └── guides/
        └── example/
            └── index.html
    ```

    The guide can therefore be accessed through a directory-style URL:

    ```text
    /guides/example/
    ```

    With `use_directory_urls: false`, the guide would normally be generated as:

    ```text
    site/guides/example.html
    ```

    The source Markdown file remains unchanged.

### C.2. Build Warnings

Consider the following illustrative output:

```text
INFO    -  Building documentation to directory: site
WARNING -  A documentation link could not be resolved.
INFO    -  Documentation built successfully
```

Why might a build complete successfully despite the warning?

Would a successful strict build guarantee that every page is visually and functionally correct?

??? success "Answer"

    A standard build can complete successfully despite warnings.

    Strict mode causes the build to fail when warnings are encountered.

    However, a successful strict build does not guarantee that:

    - Every page renders as intended.
    - The navigation provides a satisfactory user experience.
    - All external links remain accessible.
    - Every interactive feature works correctly.

    Visual and functional inspection remains necessary.

### C.3. Blog Post Metadata

Consider the following Markdown front matter:

```yaml
---
date: 2026-11-29
categories:
  - MkDocs
  - Development Environment
---
```

Explain how the Material blog plugin uses this information.

Does the post need to be explicitly registered in `nav`?

??? success "Answer"

    The `date` field provides the publication date and is used for chronological organization.

    The `categories` field associates the post with the specified categories, allowing the blog plugin to generate category-based listings when that functionality is enabled.

    Individual blog posts are normally discovered automatically from the configured posts directory.

    They do not need to be registered individually in `nav` or linked explicitly from the blog index page.

## D. Practical Application

### D.1. Initial Website Configuration

Create a basic `mkdocs.yml` configuration for a website with the following requirements:

- Website name: The Engineering Notebook.
- Source directory: `docs/`.
- Output directory: `site/`.
- Material theme.
- Top-level navigation tabs.
- Back-to-top button.
- Copy buttons for code blocks.
- Search functionality.
- Automatic blog generation.

??? success "Answer"

    ```yaml
    site_name: The Engineering Notebook

    docs_dir: docs
    site_dir: site

    theme:
      name: material
      features:
        - navigation.tabs
        - navigation.top
        - content.code.copy

    plugins:
      - search
      - blog
    ```

    The Material for MkDocs package must be installed in the intended Python environment.

    The blog plugin also requires the appropriate blog directory and index page.

### D.2. Defining Website Navigation

Consider the following project structure:

```text
docs/
├── index.md
├── blog/
│   ├── index.md
│   └── posts/
│       └── first-post.md
├── guides/
│   ├── index.md
│   ├── development-environment.md
│   └── mkdocs-basics.md
└── knowledge-checks/
    ├── index.md
    └── mkdocs-basics-knowledge-check.md
```

Define the `nav` section so that the website contains four top-level sections:

- Home
- Blog
- Technical Documentation
- Knowledge Checks

The Technical Documentation and Knowledge Checks sections should have hierarchical navigation.

??? success "Answer"

    ```yaml
    nav:
      - Home: index.md
      - Blog: blog/index.md

      - Technical Documentation:
          - Overview: guides/index.md
          - Development Environment: guides/development-environment.md
          - MkDocs: guides/mkdocs-basics.md

      - Knowledge Checks:
          - Overview: knowledge-checks/index.md
          - MkDocs: knowledge-checks/mkdocs-basics-knowledge-check.md
    ```

    All paths are relative to the configured documentation directory.

    The individual blog post does not need to be registered because the blog plugin discovers it automatically.

    Knowledge Checks remain independent of Technical Documentation.

### D.3. Linking Related Documents

A blog post is located at:

```text
docs/blog/posts/create-website-with-mkdocs.md
```

Create Markdown links from this post to:

1. `docs/guides/mkdocs-basics.md`
2. `docs/knowledge-checks/mkdocs-basics-knowledge-check.md`
3. `docs/images/example.png`, displayed as an image.

Then create a reciprocal link from the knowledge check to the blog post.

??? success "Answer"

    **Links from the blog post**

    ```markdown
    [Technical Guide](../../guides/mkdocs-basics.md)

    [Knowledge Check](../../knowledge-checks/mkdocs-basics-knowledge-check.md)

    ![Example image](../../images/example.png)
    ```

    **Link from the knowledge check**

    ```markdown
    [Related Blog Post](../blog/posts/create-website-with-mkdocs.md)
    ```

    Relative Markdown links are resolved from the directory containing the source Markdown file.

    This differs from paths in `mkdocs.yml`, which are relative to `docs_dir`.

### D.4. Configuring Enhanced Markdown

Configure MkDocs to support:

- Admonitions.
- Collapsible content.
- Enhanced and nested code fences.
- Tabbed content.
- Heading permalinks.

Then provide an example of a collapsible answer containing a Bash code block.

??? success "Answer"

    **Configuration**

    ```yaml
    markdown_extensions:
      - admonition
      - pymdownx.details
      - pymdownx.superfences
      - pymdownx.tabbed:
          alternate_style: true
      - toc:
          permalink: true
    ```

    Merge these settings into the existing `markdown_extensions` section rather than introducing a duplicate top-level key.

    **Markdown example**

    ````markdown
    ??? success "Answer"

        Build the website using:

        ```bash
        mkdocs build --strict
        ```
    ````

    The answer content must be indented beneath the collapsible block declaration.

    Verify the configuration with a strict build and inspect the rendered result using the development server.

## E. Troubleshooting

### E.1. Configuration File Cannot Be Located

Running `mkdocs build` produces:

```text
Config file 'mkdocs.yml' does not exist.
```

The configuration file exists somewhere within the project.

How would you investigate and resolve the problem?

??? success "Answer"

    **Possible cause**

    The command may have been executed outside the directory containing `mkdocs.yml`.

    **Diagnosis**

    ```bash
    pwd
    ls -a
    ```

    **Resolution**

    Navigate to the project root:

    ```bash
    cd ~/Projects/engineering-notebook
    mkdocs build --strict
    ```

    Alternatively, explicitly specify the configuration file:

    ```bash
    mkdocs build -f /path/to/mkdocs.yml --strict
    ```

    **Verification**

    Confirm that MkDocs successfully locates and processes the configuration file.

### E.2. Incorrect YAML Configuration

A website previously built successfully, but after editing `mkdocs.yml`, the build fails.

The modified configuration contains:

```yaml
theme:
  name: material

theme:
  features:
    - navigation.tabs
```

Identify the problem, correct the configuration and describe how you would verify the solution.

??? success "Answer"

    **Problem**

    The configuration contains two top-level `theme` keys.

    Duplicate YAML keys may cause configuration errors or result in one definition overriding another.

    **Diagnosis**

    ```bash
    git diff -- mkdocs.yml
    mkdocs build --strict --verbose
    ```

    **Resolution**

    Merge the settings into a single `theme` section:

    ```yaml
    theme:
      name: material
      features:
        - navigation.tabs
    ```

    **Verification**

    ```bash
    mkdocs build --strict
    mkdocs serve
    ```

    Confirm that the website builds successfully and that the navigation tabs appear as intended.

### E.3. Blog Post Missing from the Website

A newly created Markdown blog post does not appear in the generated blog listing.

What would you investigate before modifying the `nav` section?

??? success "Answer"

    **Diagnosis**

    Verify that:

    - The Material blog plugin is enabled.
    - The post is located in the configured posts directory.
    - The file contains valid YAML front matter at the beginning.
    - The required publication date is present.
    - Draft-related settings are not excluding the post.

    Inspect build diagnostics:

    ```bash
    mkdocs build --strict --verbose
    ```

    **Resolution**

    Correct the relevant plugin configuration, file location or metadata.

    Do not register individual posts manually in `nav` merely to compensate for a blog generation problem.

    **Verification**

    ```bash
    mkdocs build --strict
    mkdocs serve
    ```

    Confirm that the post appears in the blog listing and can be opened successfully.

### E.4. Local Changes Are Not Reflected Online

You modify a Markdown file, successfully build the website and verify the changes through the local development server.

However, the publicly accessible website remains unchanged.

Does this necessarily indicate a problem with MkDocs?

??? success "Answer"

    No.

    Building, serving and deploying are distinct operations.

    | Operation | Purpose |
    | --- | --- |
    | Building | Generate static website files |
    | Serving | Make website files accessible through an HTTP server |
    | Deploying | Publish the website to its intended hosting environment |

    Neither `mkdocs build` nor `mkdocs serve` automatically publishes the website.

    First, verify the local build:

    ```bash
    mkdocs build --strict
    ```

    Then use the appropriate deployment workflow to publish the generated website.

    Verify the publicly accessible website after deployment.

    Detailed deployment procedures will be covered separately.
