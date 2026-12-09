---
description: Assess your understanding of development environment configuration, Linux diagnostics, Git, SSH and Markdown.
---

# Development Environment – Knowledge Check

This knowledge check accompanies the blog post [Building a Development Environment I Can Trust](../blog/posts/building-my-development-environment.md).

## A. Conceptual Understanding

### A.1. Reproducibility

Two machines report identical Python and Git versions but produce different builds. Explain three plausible causes and what evidence would distinguish them.

??? success "Answer"

    Dependency versions, interpreter resolution and configuration/environment variables can differ. Compare package inventories, executable paths, configuration origins and build logs. Matching top-level versions is necessary in some workflows but not sufficient.

### A.2. Configuration precedence

A global Git email is correct, but commits in one repository use another email. Explain how configuration scope and environment overrides could produce this.

??? success "Answer"

    Local configuration can override global configuration; environment variables can override author identity. Inspect `git config --show-origin --get-all user.email` and `git var GIT_AUTHOR_IDENT`. Existing commits are not changed by configuration edits.

## B. Command Knowledge

### B.1. Executable resolution

Compare `command -v python`, `which python` and `python -c "import sys; print(sys.executable)"`. Which evidence establishes the interpreter actually running?

??? success "Answer"

    `command -v` reports shell resolution, including aliases/functions; `which` typically searches PATH. The Python process reports its executable via `sys.executable`. Use them together to distinguish shell resolution from runtime identity.

### B.2. Resource diagnostics

A machine reports little free RAM but substantial available RAM. Which commands distinguish memory pressure, swap usage and disk exhaustion?

??? success "Answer"

    Use `free -h`, `swapon --show` and `df -h`. Available memory estimates memory usable without swapping; low free memory alone is not evidence of pressure.

## C. Output Interpretation

### C.1. Identity mismatch

`git config --global user.email` reports A, `git config --local user.email` reports B, and `git var GIT_AUTHOR_IDENT` reports C. Explain the evidence and next diagnostic step.

??? success "Answer"

    B normally overrides A, but C is the effective author identity. Inspect `GIT_AUTHOR_EMAIL` and related environment variables and configuration origins; do not assume the global setting is defective.

### C.2. SSH versus repository access

`ssh -T git@github.com` identifies the expected account, but `git fetch` fails with repository not found. What has and has not been established?

??? success "Answer"

    SSH authentication succeeded; repository authorization and the remote path remain unverified. Inspect `git remote -v`, repository scope and account permissions.

## D. Practical Application

### D.1. Environment audit

Design a minimal audit that records OS, CPU, RAM, storage, executable resolution and Git configuration provenance without exposing credentials.

??? success "Answer"

    Use `cat /etc/os-release`, `lscpu`, `free -h`, `df -h`, `command -v`, version commands and targeted `git config --show-origin --get` queries. Redact personal paths, emails and remote credentials before publication. Consult [Git documentation](https://git-scm.com/doc) for configuration details.

### D.2. Markdown rendering

A fenced code block renders as ordinary text inside a list. Explain how to isolate indentation from extension configuration as the cause.

??? success "Answer"

    Test a minimal top-level fenced block, then nest it with consistent indentation. Compare source and rendered output and inspect enabled Markdown extensions.

## E. Troubleshooting

### E.1. Editor returns immediately

Git launches VS Code but immediately reports an empty commit message. Diagnose without changing global settings blindly.

??? success "Answer"

    Inspect `git var GIT_EDITOR`, `git config --show-origin --get core.editor` and `GIT_EDITOR`. Correct the responsible override to `code --wait` if appropriate, then verify the effective editor and test an editing operation.
