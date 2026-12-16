---
description: Assess your understanding of MkDocs, Material for MkDocs, website configuration, navigation, blog generation and build validation.
---

# MkDocs – Knowledge Check

This knowledge check accompanies the blog post [Building a Documentation Website with MkDocs](../blog/posts/create-website-with-mkdocs.md).

## A. Conceptual Understanding

### A.1. Discovery versus navigation

A page builds and is accessible through a link but is absent from the sidebar. Explain why this can be intentional.

??? success "Answer"

    In MkDocs, page generation and navigation structure are separate mechanisms.

    A Markdown file under docs/ can be processed and converted into an HTML page without being explicitly registered in the nav section of mkdocs.yml.

    Why this can be intentional

        - Reduced navigation clutter: Supporting documents do not need individual sidebar entries.
        - Contextual navigation: Readers access supplementary material directly from the relevant guide or blog post.
        - Clearer hierarchy: The sidebar presents primary topics rather than every available document.
        - Separation of concerns: The filesystem determines content organisation, while nav determines the explicit navigation hierarchy.

### A.2. Build versus deployment

A local build succeeds but the public site remains unchanged. Explain the independent stages and evidence needed.

??? success "Answer"
    
    A successful local MkDocs build does not guarantee that the public website has been updated. Building, version control, deployment and public delivery are independent stages, each requiring separate verification.

## B. Command Knowledge

### B.1. Interpreter selection

MkDocs is installed in .venv but the shell resolves a global executable. Build using the intended environment and verify the version.

??? success "Answer"

    1. Diagnose the current environment'

        ```bash
        command -v python`
        command -v mkdocs
        mkdocs --version
        ```


        To list all MkDocs executables available through PATH:

        ```bash
        type -a mkdocs
        ```


    2. Activate the virtual environment

        From the project root:

        ```bash
            source .venv/bin/activate
        ```

        Verify that the intended executables are now resolved:

        ```bash
        command -v python
        command -v mkdocs
        python -m mkdocs --version
        ```

        Both executable paths should point to the project's `.venv/bin/` directory.

    3. Build using the intended environment

        ```bash
        python -m mkdocs build --strict
        ```


        Using `python -m mkdocs` ensures that MkDocs is executed as a module using the selected Python interpreter, rather than relying on the resolution of the standalone mkdocs executable.

    
    4. Alternative: bypass activation entirely

        The most explicit and reliable approach is to invoke the virtual environment's Python interpreter directly:

        ```bash
        .venv/bin/python -m mkdocs --version
        .venv/bin/python -m mkdocs build --strict
        ```


    To additionally verify the installed package version and location:
    `.venv/bin/python -m pip show mkdocs`

## C. Output Interpretation

### C.1. Relative references

A post under blog/posts contains 

- `[Technical Guide](../../guides/create-website-with-mkdocs-guide.md)`
- `[Knowledge Check](../../knowledge-checks/create-website-with-mkdocs-knowledge-check.md)`
- `[Example image](../../images/example.png)`

Explain how moving the source post one level upward affects these paths.

??? success "Answer"

    Each path is relative to the directory containing the source file. Moving the source file one directory level upward requires one fewer parent-directory traversal (../), provided that the target locations remain unchanged. The paths shown are illustrative; verify the actual target locations and the resulting URLs in the rendered website.

### C.2. Blog generation

A post is present in blog/posts but absent from the chronological listing. Identify evidence to inspect before editing nav.

??? success "Answer"


    The chronological blog listing is generated dynamically by the Material for MkDocs blog plugin rather than explicitly defined in the `nav` section of `mkdocs.yml`. Therefore, a missing post does not necessarily indicate a navigation configuration issue. The reason can be one of the following:

    - **File location:** Verify that the post resides in the directory configured by the blog plugin's `post_dir` option (normally `docs/blog/posts/`).
    - **Front matter:** Ensure that the YAML front matter appears at the beginning of the Markdown file and contains a valid publication date.
    - **Draft status:** Check whether the post contains `draft: true` or whether the plugin is configured to treat future-dated posts as drafts.
    - **Publication date:** Verify that the date is correct. An incorrect date may cause the post to appear elsewhere in the chronological listing.
    - **Pagination:** Check subsequent pages of the blog listing before concluding that the post is missing.
    - **Plugin configuration:** Inspect the `blog` plugin configuration in `mkdocs.yml`, particularly its directory, draft and pagination settings.
    - **Build output:** Run `mkdocs build --strict` and inspect the output for warnings or errors related to the post.
    - **Generated HTML:** Inspect the generated files under `site/` to determine whether the post itself was built and whether it appears in the generated blog listing.
    - **Deployment status:** If the post appears locally but not on the public website, verify that the latest version has been successfully deployed.

## D. Practical Application

### D.1. Navigation design

Design a guide landing page that links to individual documents while preserving a hierarchical sidebar. Explain the maintenance cost.

??? success "Answer"

    A guide landing page can be implemented using an `index.md` file containing links to individual technical documents, while the `nav` section of `mkdocs.yml` defines the hierarchical sidebar.

    - Directory structure

    ```text
    docs/
    └── guides/
        ├── index.md
        ├── development-environment-guide.md
        ├── python-virtual-environments-guide.md
        └── git-remotes-guide.md
    ```

    - Guide landing page

    The `docs/guides/index.md` file provides an overview of the available guides, accompanied by short descriptions and relative Markdown links.

    ```markdown
    ## Technical Guides

    This section contains detailed technical guides covering development
    tools, environments and engineering practices.

    ### Development Environment

    - [Development Environment](development-environment-guide.md)
    - [Python Virtual Environments](python-virtual-environments-guide.md)

    ### Version Control

    - [Git Remotes](git-remotes-guide.md)
    ```

    - Hierarchical navigation

    The corresponding `nav` configuration in `mkdocs.yml` defines the sidebar hierarchy:

    ```yaml
    nav:
    - Home: index.md
    - Technical Guides:
        - Overview: guides/index.md
        - Development Environment:
            - Setup: guides/development-environment-guide.md
            - Python Virtual Environments: guides/python-virtual-environments-guide.md
        - Version Control:
            - Git Remotes: guides/git-remotes-guide.md
    ```

    The landing page provides contextual navigation through Markdown links, while the sidebar provides structured, hierarchical navigation through the explicit `nav` configuration.

    - Maintenance cost

    This arrangement introduces a degree of redundancy because document references are maintained in two independent locations:

        - `index.md`, which defines the links displayed on the landing page.
        - `mkdocs.yml`, which defines the hierarchical sidebar.

    Whenever a guide is added, renamed, moved or deleted, both locations may need to be updated. Other Markdown files referencing the affected guide may also require modifications.

    Failure to maintain these references consistently can result in broken links, missing sidebar entries or inconsistencies between the landing page and the sidebar.

    A successful build should be followed by a visual inspection of the landing page and sidebar, since build validation cannot guarantee that both navigation structures are conceptually consistent.

    - Conclusion

    Maintaining both a guide landing page and a hierarchical sidebar introduces additional maintenance overhead. However, the two mechanisms serve complementary purposes: the landing page provides a contextual overview of the available documentation, while the sidebar provides persistent, structured navigation.

### D.2. Cross-link verification

From a knowledge check, assess `[Related Blog Post](../blog/posts/create-website-with-mkdocs.md)` after moving the target post. Design validation beyond a successful build.

??? success "Answer"

    The link is relative to the directory containing the knowledge-check file. Moving the target post requires recalculating the relative path.

    Locate the target and identify affected references:

    ```bash
    find docs/ -name 'create-website-with-mkdocs.md'
    git grep -n -F 'create-website-with-mkdocs.md' -- 'docs/*.md'
    ```

    Update the affected links and validate them:

    1. **Source:** Use `realpath -e` from the source file's directory to verify that the updated path resolves to the intended file.
    2. **Build:** Run `mkdocs build --strict` and inspect any warnings.
    3. **Rendered website:** Run `mkdocs serve`, inspect the generated URL and click the link to verify the destination.
    4. **Deployment:** Repeat the validation on the public website after deployment.

    A successful build alone does not guarantee that a link points to the intended document or that the updated website has been deployed.

## E. Troubleshooting

### E.1. Missing assets

An image renders locally but fails after deployment to a project subpath. Diagnose likely URL and case issues.

??? success "Answer"

    Two likely causes are:

    - **Incorrect URL:** A root-relative path such as `/assets/images/diagram.png` omits the deployment subpath (`/engineering-notebook/`). Prefer a relative Markdown path and verify `site_url` in `mkdocs.yml`.
    - **Case mismatch:** `diagram.png` and `Diagram.png` may be treated differently on the deployment server.

    Verify the filename and Git tracking:

    ```bash
    find docs/ -iname 'diagram.png'
    git ls-files | grep -i 'diagram.png'
    ```

    Run `mkdocs build --strict`, verify that the image exists under `site/`, and inspect the failed URL in the browser's Network tab. Confirm that the corrected image loads after deployment.
