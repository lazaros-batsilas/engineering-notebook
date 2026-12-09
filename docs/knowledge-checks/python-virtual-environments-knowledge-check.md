---
description: Assess your understanding of Python virtual environments, interpreter selection, shell activation, dependency management and Git integration.
---

# Python Virtual Environments – Knowledge Check

This knowledge check accompanies the blog post [Python Virtual Environments: Beyond the Basics](../blog/posts/virtual-environments-beyond-the-activation-command.md).

## A. Conceptual Understanding

### A.1. Isolation boundaries

Two virtual environments use the same base interpreter. One imports a package installed globally and the other cannot. Explain how this can occur without activation being involved.

??? success "Answer"

    Inspect `pyvenv.cfg`: include-system-site-packages may differ. Also inspect `sys.path` and PYTHONPATH. Activation is not what controls Python package isolation.

### A.2. Portability

A copied virtual environment has valid package files but its console scripts fail. Explain why rebuilding is preferable.

??? success "Answer"

    Console scripts can contain absolute interpreter paths; environments can also depend on base interpreter and platform. Recreate with the intended Python and dependency specification.

## B. Command Knowledge

### B.1. Interpreter-bound installation

A shell resolves pip and python to different environments. Install a package into a specific environment without activation and verify it.

??? success "Answer"

    Use `.venv/bin/python -m pip install PACKAGE`, then `.venv/bin/python -m pip show PACKAGE`. This binds pip to the intended interpreter.

### B.2. Dependency evidence

Compare `pip freeze`, `pip check` and an application test suite as evidence of reproducibility.

??? success "Answer"

    Freeze records installed versions; check verifies declared dependency compatibility; tests verify selected runtime behavior. None alone guarantees reproducibility.

## C. Output Interpretation

### C.1. Conflicting indicators

VIRTUAL_ENV=/project/.venv, sys.prefix=/usr, sys.base_prefix=/usr. Explain the apparent contradiction.

??? success "Answer"

    The shell variable suggests activation or manual assignment, but the running interpreter is not using a standard venv. An absolute system Python invocation or altered PATH can cause this.

### C.2. Unactivated execution

VIRTUAL_ENV is unset, sys.prefix=/project/.venv and sys.base_prefix=/usr. Infer runtime and shell state.

??? success "Answer"

    A venv interpreter is running; activation is not evidenced. Direct invocation of `.venv/bin/python` can produce this state.

## D. Practical Application

### D.1. Clean rebuild

Design a reproducibility test that does not alter the working environment.

??? success "Answer"

    Create a separate ignored test venv with the intended Python, install from requirements, run pip check and tests, compare relevant versions and remove the temporary environment after verification.

### D.2. Tracked environment

A .venv directory was committed before .gitignore was added. Stop tracking it without deleting local files.

??? success "Answer"

    Add the ignore rule, inspect `git ls-files -- .venv/`, run `git rm -r --cached .venv/`, review staged changes and commit. Verify no tracked entries remain; prior history is unaffected.

## E. Troubleshooting

### E.1. Wrong package location

An import fails after pip reports successful installation. Diagnose the mismatch without reinstalling globally.

??? success "Answer"

    Compare `command -v python`, `command -v pip`, `python -m pip --version`, `sys.executable` and `sys.path`. Install through the intended interpreter and retest the import.
