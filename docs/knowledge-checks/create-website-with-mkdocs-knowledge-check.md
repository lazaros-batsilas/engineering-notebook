---
description: Assess your understanding of MkDocs, Material for MkDocs, website configuration, navigation, blog generation and build validation.
---

# MkDocs – Knowledge Check

This knowledge check accompanies the blog post [Building a Documentation Website with MkDocs](../blog/posts/create-website-with-mkdocs.md).

## A. Conceptual Understanding

### A.1. Discovery versus navigation

A page builds and is accessible through a link but is absent from the sidebar. Explain why this can be intentional.

??? success "Answer"

    Document discovery and nav registration are distinct. Explicit nav can omit a built page; links can still reach it. Check build warnings and intended information architecture.

### A.2. Build versus deployment

A local build succeeds but the public site remains unchanged. Explain the independent stages and evidence needed.

??? success "Answer"

    Build generates static files; deployment publishes them. Inspect deployment workflow, artifact and published revision; local serving does not publish.

## B. Command Knowledge

### B.1. Interpreter selection

MkDocs is installed in .venv but the shell resolves a global executable. Build using the intended environment and verify the version.

??? success "Answer"

    Use `.venv/bin/python -m mkdocs --version` and `.venv/bin/python -m mkdocs build --strict`. This avoids ambiguous shell executable selection.

## C. Output Interpretation

### C.1. Relative references

A post under blog/posts contains `[Technical Guide](../../guides/create-website-with-mkdocs-guide.md)`, `[Knowledge Check](../../knowledge-checks/create-website-with-mkdocs-knowledge-check.md)` and `[Example image](../../images/example.png)`. Explain how moving the source post one level upward affects these paths.

??? success "Answer"

    Each path is relative to the source file directory; moving upward requires one fewer parent traversal if targets stay fixed. Verify actual targets and rendered URLs; these are illustrative paths.

### C.2. Blog generation

A post is present in blog/posts but absent from the chronological listing. Identify evidence to inspect before editing nav.

??? success "Answer"

    Inspect front matter, publication date, draft settings, plugin configuration and build output. Blog listing generation is not equivalent to explicit nav registration.

## D. Practical Application

### D.1. Navigation design

Design a guide landing page that links to individual documents while preserving a hierarchical sidebar. Explain the maintenance cost.

??? success "Answer"

    Use an index with contextual Markdown links and explicit nav for sidebar hierarchy. The duplication is intentional but both must be updated when paths change.

### D.2. Cross-link verification

From a knowledge check, assess `[Related Blog Post](../blog/posts/create-website-with-mkdocs.md)` after moving the target post. Design validation beyond a successful build.

??? success "Answer"

    Resolve the relative target, update references if needed, run strict build and inspect the rendered page. A successful build alone does not establish that every external link or semantic destination is correct.

## E. Troubleshooting

### E.1. Missing assets

An image renders locally but fails after deployment to a project subpath. Diagnose likely URL and case issues.

??? success "Answer"

    Inspect generated HTML and browser network errors, compare case-sensitive filenames and distinguish root-relative from document-relative URLs. Correct the source path and rebuild/deploy.
