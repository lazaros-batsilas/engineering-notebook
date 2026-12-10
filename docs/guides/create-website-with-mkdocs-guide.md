---
description: Creating a static website based on Markdown files with MkDocs and Material for MkDocs
---

# Building and Configuring a Website with MkDocs

This guide provides practical configuration examples for building and maintaining a documentation website using MkDocs and Material for MkDocs.

For the motivation and architectural decisions behind this project, see [related post](../blog/posts/create-website-with-mkdocs.md)

## 1. Project Structure

The current project has the following structure:

```text
project-name/
├── .venv/
├── docs/
│   ├── index.md
│   ├── blog/
│   │   ├── index.md
│   │   └── posts/
│   ├── guides/
│   │   ├── index.md
│   │   └── ...
│   ├── reference/
│   │   ├── index.md
│   │   └── ...
│   └── images/
├── site/
├── mkdocs.yml
├── requirements.txt
└── .gitignore
```

| Component | Purpose |
|---|---|
| `docs/` | Markdown source files and static assets |
| `site/` | Generated static website |
| `mkdocs.yml` | Website configuration |
| `.venv/` | Isolated Python environment |
| `requirements.txt` | Declared Python dependencies |

The `site/` and `.venv/` directories should normally be excluded from version control, as they can be recreated.

## 2. Configuring MkDocs

The central configuration file for MkDocs is `mkdocs.yml`. Its main components are general settings, theme configuration, plugins, Markdown extensions and navigation. Each of these is explained below.

### 2.1. General Settings

This section defines the general website settings.

```yaml
site_name: The Engineering Notebook
site_description: A practical journey through software engineering and AI
docs_dir: docs
site_dir: site
use_directory_urls: true
```

| Setting | Purpose |
|---|---|
| `site_name` | Website name |
| `site_description` | Website description |
| `site_url` | Canonical public website URL |
| `docs_dir` | Source directory (default: `docs`) |
| `site_dir` | Output directory (default: `site`) |
| `repo_url` | Source repository URL |
| `repo_name` | Repository display name |
| `use_directory_urls` | Controls the generated URL structure |

### 2.2. Theme Configuration

The `theme` section configures Material for MkDocs.

```yaml
theme:
  name: material
  language: en
  features:
    - navigation.tabs
    - navigation.sections
    - navigation.top
    - content.code.copy
    - toc.follow
```

Common Material features include:

| Feature | Functionality |
|---|---|
| `navigation.tabs` | Displays top-level navigation tabs |
| `navigation.tabs.sticky` | Keeps navigation tabs visible when scrolling |
| `navigation.sections` | Displays navigation groups as sidebar sections on wide screens |
| `navigation.expand` | Expands collapsible navigation groups |
| `navigation.indexes` | Makes section headings link to their index pages |
| `navigation.top` | Provides a back-to-top button |
| `navigation.footer` | Provides previous and next page links |
| `toc.follow` | Keeps the active heading visible in the table of contents |
| `toc.integrate` | Integrates the table of contents into the navigation sidebar |
| `content.code.copy` | Adds copy buttons to code blocks |

Material also supports light and dark modes through the `palette` configuration. Merge this example into the existing `theme` section rather than creating a second `theme` key:

```yaml
theme:
  name: material
  palette:
    - scheme: default
      toggle:
        icon: material/weather-night
        name: Switch to dark mode
    - scheme: slate
      toggle:
        icon: material/weather-sunny
        name: Switch to light mode
```

### 2.3. Plugins

Plugins extend the functionality of MkDocs.

```yaml
plugins:
  - search
  - blog
```

| Plugin | Purpose |
|---|---|
| `search` | Generates a searchable index of website content |
| `blog` | Automatically discovers and organizes blog posts |

The search plugin is enabled by default when no explicit plugin list is provided. When defining a custom plugin list, include it explicitly to retain search functionality.

The blog plugin is provided by Material for MkDocs and automates the discovery, processing and organization of blog posts, eliminating the need to manually register individual posts in the navigation configuration.

### 2.4. Markdown Extensions

Markdown extensions provide additional formatting capabilities.

```yaml
markdown_extensions:
  - admonition
  - attr_list
  - footnotes
  - toc:
      permalink: true
  - pymdownx.details
  - pymdownx.highlight
  - pymdownx.superfences
  - pymdownx.tabbed:
      alternate_style: true
```

| Extension | Functionality |
|---|---|
| `admonition` | Notes, warnings and informational blocks |
| `attr_list` | Additional attributes for Markdown elements |
| `footnotes` | Footnote support |
| `toc` | Table of contents and heading permalinks |
| `pymdownx.details` | Collapsible content blocks |
| `pymdownx.highlight` | Advanced code highlighting |
| `pymdownx.superfences` | Enhanced and nested code fences |
| `pymdownx.tabbed` | Tabbed content |

**Admonition example:**

```markdown
!!! warning
    Do not modify generated files directly in site/.
```

**Collapsible content example:**

```markdown
??? note "Additional Information"
    This content is initially collapsed.
```

**Code block with a title and line numbers:**

````markdown
```python title="example.py" linenums="1"
print("Hello, world!")
```
````

## 3. Organizing the Website

The `nav` section defines the navigation hierarchy independently of the physical directory structure. A simple example is given below.

```yaml
nav:
  - Home: index.md
  - Blog: blog/index.md
  - Technical Guides:
      - Overview: guides/index.md
      - Development Environment: guides/building-my-development-environment-guide.md
      - Python Virtual Environments: guides/virtual-environments-beyond-the-activation-command-guide.md
      - MkDocs: guides/create-website-with-mkdocs-guide.md
  - Technical Reference:
      - Overview: reference/index.md
      - Git Remotes: reference/git-remotes-reference.md
```

All paths in the `nav` section are relative to the configured documentation directory (`docs/` by default), rather than the project root.

The configuration defines four distinct navigation sections:

- **Home:** The main landing page, providing an overview of the website and access to its different sections.
- **Blog:** Personal reflections and discoveries throughout my learning journey.
- **Technical Guides:** Practical instructions for accomplishing specific tasks.
- **Technical Reference:** Structured documentation for future consultation.

Each section has a corresponding `index.md` file that serves as its landing or overview page.

There are three different approaches:

1. **Standalone landing page (Home):** The navigation entry points directly to `index.md`. This file provides introductory content and may contain links to other sections or documents. No additional Markdown files are explicitly registered under this navigation entry in `mkdocs.yml`.
2. **Hierarchical navigation (Technical Guides and Technical Reference):** In this arrangement, the `index.md` files contain links to individual Markdown files. The same files are also explicitly registered in the `nav` section of `mkdocs.yml`. Although this introduces some redundancy, it is intentional, as the two mechanisms serve different purposes. Markdown links allow readers to navigate directly between documents, whereas entries in `mkdocs.yml` define the higher-level navigation structure, including the hierarchy, ordering and links displayed in the sidebar.
3. **Automatically generated navigation (Blog):** The navigation entry points to `blog/index.md`. Unlike the previous arrangement, individual blog posts do not need to be explicitly registered. The Material blog plugin automatically discovers the Markdown files in `blog/posts/` and generates a chronological listing based on their publication dates.

This information is summarised in the table below.

| Characteristic | Home | Guides and Reference | Blog |
|---|---|---|---|
| Dedicated index page | Yes | Yes | Yes |
| Individual articles registered in `nav` | No | Yes | Not required |
| Automatic article discovery | No | No | Yes |
| Article ordering | Manual | Manual | Chronological |
| Blog plugin required | No | No | Yes |

Individual Markdown files can be generated and accessed even when they are not explicitly registered in `nav`.

However, registering them provides control over the navigation hierarchy, sidebar entries and page ordering.

## 4. Configuring the Blog

The blog plugin automatically generates the blog listing without requiring individual post links or navigation entries.

### 4.1. Blog Structure

By default, the blog index is located in `docs/blog/` and individual posts in `docs/blog/posts/`. These locations are configurable.

```text
docs/
└── blog/
    ├── index.md
    └── posts/
        ├── first-article.md
        └── second-article.md
```

The blog plugin must be enabled:

```yaml
plugins:
  - search
  - blog
```

Individual posts require neither explicit links in the blog index nor separate navigation entries.

### 4.2. Blog Post Metadata

Each blog post must contain YAML front matter: a metadata block at the beginning of the Markdown file, enclosed by triple hyphens.

```markdown
---
date: 2026-11-29
categories:
  - MkDocs
  - Development Environment
---
```

The `date` field is required and determines chronological ordering. The optional `categories` field allows the blog plugin to group related posts and generate category pages. The search plugin independently generates a searchable index of website content.

Additional metadata can associate posts with authors or mark them as drafts.

### 4.3. Additional Blog Configuration

Additional options for the blog plugin can be defined in the `mkdocs.yml` file.

```yaml
plugins:
  - search
  - blog:
      blog_dir: blog
      post_dir: "{blog}/posts"
      post_url_format: "{date}/{slug}"
      archive: true
      categories: true
      pagination: true
```

| Setting | Purpose |
|---|---|
| `blog_dir` | Blog root directory |
| `post_dir` | Directory containing blog posts |
| `post_url_format` | Generated post URL structure |
| `archive` | Chronological archives |
| `categories` | Category pages |
| `pagination` | Splits post listings into multiple pages |

Changing the URL format after publication may invalidate existing external links.

## 5. Building and Serving

### 5.1. Building the Website

```bash
mkdocs build
```

This generates the static website in `site/`, including HTML, CSS, JavaScript and other assets.

To treat warnings as build failures:

```bash
mkdocs build --strict
```

For additional diagnostic information:

```bash
mkdocs build --strict --verbose
```

### 5.2. Serving the Website Locally

```bash
mkdocs serve
```

Default address:

```text
http://127.0.0.1:8000/
```

The development server automatically detects changes to source files, rebuilds the website and reloads the browser.

To use an alternative port:

```bash
mkdocs serve -a 127.0.0.1:8080
```

Stop the server using `Ctrl+C`.

### 5.3. Serving Generated Files Independently

The generated website can be served without MkDocs.

```bash
mkdocs build --strict
python3 -m http.server 8080 --bind 127.0.0.1 --directory site
```

The website is accessible at:

```text
http://127.0.0.1:8080/
```

The `--bind` option restricts access to the local machine. Python is used here merely as a convenient HTTP server. Other static web servers can serve the same files without requiring Python or MkDocs.

### 5.4. Building, Serving and Deploying

| Operation | Purpose |
|---|---|
| Building | Generates static files from source content |
| Serving | Makes website files accessible through an HTTP server |
| Deploying | Publishes the website to its intended hosting environment |

A successful build does not automatically deploy the website.

### 5.5. Useful Commands

| Command | Purpose |
|---|---|
| `mkdocs --version` | Display the installed version |
| `mkdocs build` | Generate the website |
| `mkdocs build --strict` | Build and fail on warnings |
| `mkdocs build --verbose` | Display diagnostic information |
| `mkdocs serve` | Start the development server |
| `mkdocs serve -a 127.0.0.1:8080` | Use an alternative port |
| `mkdocs build --help` | Display build options |
| `mkdocs serve --help` | Display server options |

## Supplementary Documentation

This article accompanies the blog post [Create Website with MkDocs.](../blog/posts/create-website-with-mkdocs.md)

- [Troubleshooting and Diagnostics](troubleshooting/create-website-with-mkdocs-troubleshooting.md)
- [Command Reference](command-reference/create-website-with-mkdocs-commands.md)
- [Knowledge Check](../knowledge-checks/create-website-with-mkdocs-knowledge-check.md)

## Further Reading
For more information see the following:
- [MkDocs Configuration Reference](https://www.mkdocs.org/user-guide/configuration/)
- [MkDocs Command-Line Interface](https://www.mkdocs.org/user-guide/cli/)
