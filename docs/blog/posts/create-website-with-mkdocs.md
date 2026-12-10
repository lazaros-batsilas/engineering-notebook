---
date: 2026-11-29
categories:
  - MkDocs
  - Development Environment
---

# Building a Documentation Website with MkDocs

From the outset of this project, one of my main goals was to document my experiences with practical and relevant tasks. I wanted to share not only what I had developed but also my thoughts, insights and lessons learned throughout the process. I therefore decided that a blog would be the most suitable medium for sharing these experiences.

`MkDocs` is a static site generator that transforms Markdown files into a website. Its approach aligns well with my objectives for the project. `Material for MkDocs` extends its functionality by providing enhanced visual presentation, flexible navigation and additional features.

In this article, I document my experience of creating and configuring a static website with MkDocs. Deployment will be covered in a future post.

<!-- more -->

## Understanding the MkDocs Configuration

MkDocs and Material for MkDocs rely on YAML for configuration and Markdown for content. The central configuration file is `mkdocs.yml`, which defines the structure, appearance and functionality of the website.

Some of its main configuration sections are:

| Configuration | Purpose |
|---|---|
| General settings | Define the website name, description, URL and directory locations. |
| `plugins` | Enable additional functionality, such as search capabilities and automatic blog generation. |
| `markdown_extensions` | Extend Markdown functionality with features such as admonitions, enhanced code blocks and advanced formatting. |
| `nav` | Define the structure and hierarchy of the website's navigation. |
| `theme` | Select and configure the theme, including the appearance and navigation features provided by Material for MkDocs. |

The configuration used in this project can be found in the relevant [technical guide](../../guides/create-website-with-mkdocs-guide.md)

## Organizing the Website

The website is organized into four distinct sections:

- **Home:** The main landing page, providing an overview of the website and access to its different sections.
- **Blog:** Personal reflections and discoveries throughout my learning journey.
- **Technical Guides:** Practical instructions for accomplishing specific tasks.
- **Technical Reference:** Structured documentation for future consultation.

Each section has its own `index.md` file and a corresponding entry in the `nav` section of `mkdocs.yml`. Depending on the purpose of each section, I adopted three different navigation arrangements:

1. **Standalone landing page (Home):** The navigation entry points directly to `index.md`. The homepage provides introductory content and links to the main sections of the website. However, no subordinate pages are explicitly registered under the Home navigation entry in `mkdocs.yml`.

2. **Hierarchical navigation (Technical Guides and Technical Reference):** In this arrangement, the `index.md` files contain links to individual Markdown documents. These documents can, in turn, contain links to other documents, creating multiple levels of navigation. The navigation hierarchy is also explicitly defined in the `nav` section of `mkdocs.yml`.  Although this introduces some redundancy, it is intentional, as the two mechanisms serve distinct purposes. Markdown links allow readers to navigate directly between related documents, whereas the `nav` configuration defines the overall navigation structure, including the hierarchy, ordering and links displayed in the sidebar.

3. **Automatically generated navigation (Blog):** The navigation entry points to `blog/index.md`. Unlike the previous arrangement, individual blog posts do not need to be explicitly registered. The Material blog plugin automatically discovers the Markdown files in `blog/posts/` and generates a chronological listing based on their publication dates.

An important detail is that paths in the `nav` section are relative to the configured documentation directory (`docs/` by default), whereas relative links within Markdown files are resolved based on the location of each individual file.

## Building and Serving

To generate the static website, I use:

```bash
mkdocs build --strict
```

This command generates the static website in the `site/` directory, including HTML files, stylesheets, JavaScript and other assets. The generated files require neither MkDocs nor Python to be served by a static web server.

The `--strict` option causes the build to fail when warnings are encountered, making it particularly useful before committing or deploying changes.

To preview the website locally, I use:

```bash
mkdocs serve
```

The development server automatically detects changes to source files, rebuilds the website and reloads the browser. By default, the website is accessible at `http://127.0.0.1:8000/`.

Building and serving the website locally should not be confused with deployment. Deployment involves publishing the generated files to a hosting environment so that the website becomes accessible to its intended audience.

## The Future of MkDocs

Material for MkDocs has entered maintenance mode, with active feature development discontinued. Critical bug fixes and security updates will continue until May 5, 2027, when official maintenance is scheduled to end. Existing websites will remain functional, but future security and compatibility issues may no longer be addressed.

The developers of Material for MkDocs have shifted their efforts towards [Zensical](https://zensical.org/), a next-generation, open-source static site generator designed to overcome the architectural limitations of MkDocs. 

A future migration may therefore become necessary.

## What I Learned

- A relatively simple YAML configuration can define the structure, appearance and functionality of an entire documentation website.
- The `index.md` files serve as landing or overview pages for the different sections of the website.
- Index pages can contain links to other Markdown files, allowing readers to navigate directly between documents through their content.
- Individual Markdown files can also be explicitly registered in the `nav` section of `mkdocs.yml`. This determines the navigation hierarchy, ordering and links displayed in the sidebar.
- The Material blog plugin automatically discovers blog posts in the blog/posts/ directory and generates a chronological listing based on their publication dates. Individual posts require neither explicit links in the blog index page nor separate entries in the nav section of mkdocs.yml.

## Supplementary Documentation

- [MkDocs - Technical Guide](../../guides/create-website-with-mkdocs-guide.md)
- [MkDocs - Troubleshooting](../../guides/troubleshooting/create-website-with-mkdocs-troubleshooting.md)
- [MkDocs - Command Reference](../../guides/command-reference/create-website-with-mkdocs-commands.md)
- [MkDocs - Knowledge Check](../../knowledge-checks/create-website-with-mkdocs-knowledge-check.md)