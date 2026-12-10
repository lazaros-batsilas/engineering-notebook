## Troubleshooting and Diagnostics
### Mkdocs and Material for Mkdocs

### A.1. MkDocs Command Is Not Recognized

When attempting to build or serve the website, the shell may return:

```text
mkdocs: command not found
```

Possible causes include:

- The virtual environment has not been activated.
- MkDocs is not installed in the selected Python environment.
- The executable is not accessible through `PATH`.

Inspect the current environment:

```bash
command -v python
command -v mkdocs
python -m pip show mkdocs
```

Activate the intended virtual environment:

```bash
source .venv/bin/activate
```

If the required dependencies are missing, install them:

```bash
python -m pip install -r requirements.txt
```

Verify the installation:

```bash
mkdocs --version
```

### A.2. MkDocs Cannot Locate Its Configuration File

Executing a MkDocs command may produce the following error:

```text
Config file 'mkdocs.yml' does not exist.
```

This typically indicates that the command was executed outside the project root.

Inspect the current working directory and its contents:

```bash
pwd
ls -a
```

Navigate to the project root:

```bash
cd ~/Projects/engineering-notebook
```

Alternatively, explicitly specify the configuration file:

```bash
mkdocs build -f /path/to/mkdocs.yml
```

Verify that MkDocs can locate and process the configuration:

```bash
mkdocs build --strict
```

### A.3. Invalid YAML Configuration

MkDocs may fail to build the website after modifications to `mkdocs.yml`.

Common causes include:

- Incorrect indentation.
- Missing colons.
- Incorrect nesting of configuration parameters.
- Duplicate configuration keys.
- Invalid configuration values.

Obtain detailed diagnostic information:

```bash
mkdocs build --strict --verbose
```

Inspect recent configuration changes, This shows the staged differences:

```bash
git diff --cached -- mkdocs.yml
```

Pay particular attention to nested sections such as `theme`, `plugins`, `markdown_extensions` and `nav`.

When adding functionality to an existing section, merge the new configuration into that section rather than introducing a duplicate top-level key.

After correcting the configuration, rebuild the website:

```bash
mkdocs build --strict
```

### A.4. Material Theme or Plugin Is Unavailable

MkDocs may report that a configured theme or plugin is not installed.

Verify the relevant packages:

```bash
python -m pip show mkdocs
python -m pip show mkdocs-material
```

The Material theme and its blog plugin are provided by the `mkdocs-material` package.

If the dependencies are missing, install them from the project's requirements file:

```bash
python -m pip install -r requirements.txt
```

Verify the configuration in `mkdocs.yml`:

```yaml
theme:
  name: material

plugins:
  - search
  - blog
```

Rebuild the website to verify that the theme and plugins are loaded correctly:

```bash
mkdocs build --strict
```

### A.5. A Page Is Missing from the Navigation

A Markdown file exists within `docs/`, but it does not appear in the navigation sidebar.

Inspect the following:

- The location of the Markdown file.
- The corresponding `nav` entry in `mkdocs.yml`.
- The spelling and capitalization of the file path.
- The links in the corresponding section's `index.md`.

Paths in the `nav` section are relative to the configured documentation directory, not the project root.

For example:

```yaml
nav:
  - Technical Guides:
      - Overview: guides/index.md
      - MkDocs: guides/create-website-with-mkdocs-guide.md
```

A Markdown file can be generated without being explicitly registered in `nav`. However, it may not appear in the configured navigation hierarchy.

Verify the updated navigation:

```bash
mkdocs build --strict
mkdocs serve
```

### A.6. Broken Internal Links or Missing Images

A Markdown link points to a nonexistent page, or an image is not displayed.

Common causes include:

- Incorrect relative paths.
- Renamed or relocated files.
- Incorrect capitalization of file names.
- References to deleted files.
- Incorrect heading anchors.

Run a strict build to identify detectable link problems:

```bash
mkdocs build --strict
```

Search tracked files for references to a renamed or relocated file:

```bash
git grep -nF 'old-file-name.md'
```

To display only the affected file names:

```bash
git grep -lF 'old-file-name.md'
```

Unlike paths in `mkdocs.yml`, relative Markdown links are resolved relative to the source Markdown file.

For example, a blog post located in `docs/blog/posts/` can reference an image using:

```markdown
![Description](../../images/example.png)
```

A heading within the same document can be referenced using an internal anchor:

```markdown
[Appendix A](#appendix-a)
```

Verify the corrected links and images through the development server.

### A.7. A Blog Post Does Not Appear

A newly created blog post is missing from the generated blog listing.

Verify that:

- The blog plugin is enabled.
- The post is located in the configured posts directory.
- The file contains valid YAML front matter.
- The required publication date is present.
- The post is not excluded by draft-related settings.

Example front matter:

```yaml
---
date: 2026-11-29
categories:
  - MkDocs
  - Development Environment
---
```

Obtain diagnostic information:

```bash
mkdocs build --strict --verbose
```

Individual blog posts do not normally need to be registered in the `nav` section or linked explicitly from the blog index.

The blog plugin discovers and organizes them automatically.

### A.8. Blog Categories, Pagination or Search Are Missing

The blog is generated successfully, but some expected functionality is unavailable.

Inspect the plugin configuration:

```yaml
plugins:
  - search
  - blog:
      archive: true
      categories: true
      pagination: true
```

When an explicit plugin list is provided, the search plugin must be included to retain the default search functionality.

For category pages, also verify that the relevant blog posts contain valid category metadata.

After correcting the configuration, rebuild and serve the website:

```bash
mkdocs build --strict
mkdocs serve
```

### A.9. Markdown Extensions Do Not Render Correctly

Admonitions, collapsible sections, tabbed content or enhanced code blocks may appear as ordinary text.

Verify that the required Markdown extensions are enabled:

```yaml
markdown_extensions:
  - admonition
  - attr_list
  - pymdownx.details
  - pymdownx.highlight
  - pymdownx.superfences
  - pymdownx.tabbed:
      alternate_style: true
```

Also inspect the Markdown source for incorrect syntax or indentation.

For example, the content of an admonition must be indented:

```markdown
!!! warning
    Do not modify generated files directly.
```

A successful build does not necessarily establish that all Markdown elements have rendered as intended.

Visual inspection through the development server is therefore necessary:

```bash
mkdocs serve
```

### A.10. The Development Server Cannot Start

The development server may fail to start because its default port is already occupied.

Example error:

```text
Address already in use
```

This may occur when another MkDocs server or another application is already using port 8000.

If a previously started development server is still running, stop it using `Ctrl+C` in its terminal.

Alternatively, start the server on a different port:

```bash
mkdocs serve -a 127.0.0.1:8080
```

Access the website at:

```text
http://127.0.0.1:8080/
```

### A.11. Website Changes Are Not Reflected in the Browser

Changes to Markdown files or website configuration may not appear as expected.

Verify that:

- The development server is running.
- The correct local address is open in the browser.
- The modified file belongs to the configured documentation directory.
- The changes have been saved.
- The development server has rebuilt the website successfully.

Inspect the terminal running MkDocs for build errors or warnings.

If necessary, stop and restart the development server:

```bash
mkdocs serve
```

Refresh the browser after the rebuild.

!!! warning
    Do not modify generated files directly in `site/`. These files may be overwritten during subsequent builds. Modify the source Markdown files or configuration instead.

### A.12. A Successful Build Still Produces Warnings

A standard build may complete successfully despite configuration or content warnings:

```bash
mkdocs build
```

For stricter validation, use:

```bash
mkdocs build --strict
```

For more detailed diagnostic information:

```bash
mkdocs build --strict --verbose
```

Strict mode treats warnings as build failures, while verbose mode provides additional diagnostic output.

Resolve the reported issues and repeat the strict build.

A successful strict build is an important verification step, although it does not guarantee that the website is visually or functionally correct in every respect.

### A.13. The Generated Website Does Not Work Independently

The website works through `mkdocs serve`, but problems appear when serving the generated static files.

Generate the website:

```bash
mkdocs build --strict
```

Serve the generated output independently:

```bash
python3 -m http.server 8080 --bind 127.0.0.1 --directory site
```

Access the website at:

```text
http://127.0.0.1:8080/
```

Verify the following:

- Navigation between pages.
- Internal links and images.
- Theme styling.
- Search functionality.
- Blog listing and individual posts.

This procedure helps distinguish problems related to generated static files from those associated with the MkDocs development server.

### A.14. A Successful Local Build Is Not Reflected Online

The website builds and works locally, but the publicly accessible website remains unchanged.

Building, serving and deploying are distinct operations.

| Operation | Purpose |
| --- | --- |
| Building | Generate static website files. |
| Serving | Make website files accessible through an HTTP server. |
| Deploying | Publish website files to the intended hosting environment. |

Neither `mkdocs build` nor `mkdocs serve` automatically publishes the website.

Verify the local build:

```bash
mkdocs build --strict
```

The generated files must subsequently be deployed using the appropriate hosting workflow.

Deployment procedures and related diagnostics will be covered separately.

This article accompanies the blog post [Create Website with MkDocs](../../blog/posts/create-website-with-mkdocs.md)