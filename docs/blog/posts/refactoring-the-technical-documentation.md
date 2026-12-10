---
date: 2026-12-08 10:00:00
categories:
  - Architecture
  - Navigation
  - CSS
---

# Refactoring the Technical Documentation

I decided to introduce three new sections to the project:

- Command Reference: Tables containing the commands used throughout the blog posts and technical guides.
- Troubleshooting: Practical scenarios describing common issues, diagnostic procedures and possible solutions for each technical topic.
- Knowledge Checks: Interactive quizzes and conceptual questions designed to consolidate my knowledge and support others in their own learning journeys.

In this post, I will focus on the first two additions. I will explain why and how I refactored the existing documentation, how I reconfigured the website's navigation, and how I used custom CSS to refine its visual appearance.

The Knowledge Checks section will be addressed in a future post.

<!-- more -->



!!! note "Alternative Solution"
    See also [this future post](simplifying-the-previous-solution.md) for a simplified solution to the problem of omitting the table of contents.

## Documentation Restructuring

Originally, this website consisted of three main sections: the blog, the technical guides and the technical references. While separating the blog from the technical documentation was reasonable, the distinction between the latter two sections was not particularly clear. I therefore decided to consolidate them into a single Technical Documentation section.

At the same time, I wanted to introduce a more consistent structure to the technical documentation. Specifically, I wanted to create a troubleshooting section containing meaningful diagnostic scenarios and a command reference section providing an organized presentation of useful commands.

Both sections are likely to be relevant to most technical topics. A separate technical guide can also be created to explore a topic in greater depth without making the corresponding blog post unnecessarily long or complicated. However, some topics are simple enough to be adequately covered by the blog post itself, making a separate technical guide unnecessary.

### Directory Structure and Naming Conventions

The `guides` directory contains the technical guides, along with two dedicated subdirectories for troubleshooting and command reference documents.

```text
docs/
└── guides/
    ├── index.md
    ├── troubleshooting/
    └── command-reference/
```

When a technical guide exists, its filename serves as the basis for naming the corresponding troubleshooting and command reference files. Otherwise, a consistent topic-based name is used.

The naming conventions are as follows:

```text
[guide-name]-troubleshooting.md
[guide-name]-commands.md
```

### Updating Cross-References

The refactoring process involved both manual and automated changes to existing Markdown files and their cross-references.

Some links pointed not only to another Markdown file but also to a specific section within that file, as illustrated below:

```text
[link text](<PATH TO FILE>#<HEADING ANCHOR>)
```

For example:

```markdown
[Appendix A](../../guides/virtual-environments-beyond-the-activation-command-guide.md#appendix-a-python-interpreter-and-prefix-comparison-tables)
```

Bidirectional links were also established between blog posts and their corresponding technical documentation, allowing readers to navigate easily between related documents.

## Navigation Configuration

As explained above, Markdown links establish connections between individual documents. However, these links do not explicitly define an overall navigation hierarchy.

To establish a consistent hierarchy and generate structured navigation sidebars, the relationships between documents must be defined in the `nav` section of `mkdocs.yml`.

A snippet of this configuration is shown below. Whenever a technical guide is unnecessary for a particular topic, its corresponding navigation entry is omitted.

![Navigation configuration in mkdocs.yml](../../images/nav-in-mkdocs-yml.png)

### Eliminating Redundant Navigation

A problem arose because Material for MkDocs generated two separate navigation elements:

- A navigation sidebar based on the hierarchy defined in `mkdocs.yml`.
- A table of contents based on the Markdown headings of the current page.

On the Technical Documentation landing page, these elements appeared on opposite sides of the screen and contained largely redundant information.

The initial approach was to integrate the table of contents into the primary navigation sidebar by enabling the following feature in `mkdocs.yml`:

```yaml
theme:
  features:
    - toc.integrate
```

I also attempted to suppress the table of contents on the landing page by adding the following front matter to its `index.md` file:

```yaml
---
hide:
  - toc
---
```

Unfortunately, the combination of these settings did not produce the desired result in my configuration, so I followed a different approach.

Since the automatically generated table of contents is based on Markdown headings, replacing these headings with ordinary text prevents them from appearing in the table of contents.

This introduced another issue, however: the text no longer retained the visual appearance of a heading. To address this, I introduced custom CSS styles.

## CSS Customization

Material for MkDocs supports custom stylesheets, which can be registered through the `extra_css` parameter in `mkdocs.yml`.

```yaml
extra_css:
  - stylesheets/extra.css
```

To maintain visual consistency across the website, I asked ChatGPT to generate a CSS declaration approximating the appearance of a third-level Markdown heading (`###`).

The resulting declaration was:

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

The `md-typeset` class is provided by Material for MkDocs and scopes the custom styling to the relevant typeset content areas of the website.

Although the resulting text colour differed slightly from that of the original heading, I decided to retain the theme's foreground colour variable rather than hardcode a specific colour. This preserves compatibility with both light and dark colour schemes.

The `attr_list` Markdown extension allows CSS classes to be assigned directly to Markdown elements. It can be enabled in `mkdocs.yml` as follows:

```yaml
markdown_extensions:
  - attr_list
```

The following declaration applies the previously defined `overview-heading` class to an ordinary Markdown paragraph:

```markdown
Connecting GitHub to ChatGPT
{: .overview-heading }
```

This approach preserves the visual appearance of a heading without generating a corresponding table-of-contents entry. It also separates content from presentation by keeping styling declarations in a dedicated, reusable stylesheet.

## Supplamentary Documentation
- [Refactoring the technical documentation - Troubleshooting](../../guides/troubleshooting/refactoring-the-technical-documentation-troubleshooting.md)
- [Refactoring the technical documentation - Command Reference](../../guides/command-reference/refactoring-the-technical-documentation-commands.md)
- [Refactoring the Technical Documentation - Knowledge Check](../../knowledge-checks/refactoring-the-technical-documentation-knowledge-check.md)