---
description: Assess your understanding of project renaming, repository migration, filesystem dependencies and post-migration verification.
---

# Renaming the Project – Knowledge Check

This knowledge check accompanies the blog post [Renaming the Project](../blog/posts/renaming-the-project.md).

## A. Conceptual Understanding

### A.1. Identity boundaries

A repository is renamed on GitHub and the local directory is renamed, but the website title stays unchanged. Explain which components are independent.

??? success "Answer"

    Remote repository identity, local filesystem path, remote URL and site_name are separate. Changing them does not rewrite commit history or automatically change site configuration.

## B. Command Knowledge

### B.1. Remote migration

Update the fetch URL for origin and verify whether an explicitly configured push URL still points to the old repository.

??? success "Answer"

    Use `git remote set-url origin NEW_URL`, then `git remote -v` and `git remote get-url --push origin`. Update an explicit push URL separately if needed.

## C. Output Interpretation

### C.1. Broken interpreter path

After renaming the parent directory, a console script reports bad interpreter: no such file or directory, but `.venv/bin/python` works. Explain.

??? success "Answer"

    The script shebang may contain the old absolute path. Python itself can still run while entry points fail. Recreate the environment rather than patching individual scripts.

## D. Practical Application

### D.1. Migration plan

Design a rename workflow that preserves unpublished commits, uncommitted changes and dependency reproducibility.

??? success "Answer"

    Record status and refs, preserve local work, rename remote and directory, update URLs, recreate venv from dependencies, update site configuration and references, fetch and inspect history, then build and test.

### D.2. Text migration

Replace an old project name without introducing duplicate articles or changing unrelated identifiers.

??? success "Answer"

    Search tracked files for the exact old name, classify prose versus identifiers, preview replacements, inspect diff and search for malformed phrases such as `the The Engineering Notebook`. Validate links and build.

## E. Troubleshooting

### E.1. Redirect masks stale configuration

Fetch succeeds after a repository rename despite origin still containing the old URL. Explain why this is not sufficient verification.

??? success "Answer"

    A server redirect may preserve access temporarily. Inspect and update fetch and push URLs, verify remote heads and check deployment configuration for stale references.
