---
description: Assess your understanding of Python virtual environments, interpreter selection, shell activation, dependency management and Git integration.
---

# Python Virtual Environments – Knowledge Check

This knowledge check accompanies the blog post [Python Virtual Environments: Beyond the Basics](../blog/posts/virtual-environments-beyond-the-activation-command.md).

## A. Conceptual Understanding

### A.1. Isolation boundaries

Two virtual environments use the same base interpreter. One imports a package installed globally and the other cannot. Explain how this can occur without activation being involved.

??? success "Answer"

    Virtual environments created from the same base interpreter can have different configurations regarding access to globally installed packages.

    Inspect the `pyvenv.cfg` file in each environment:

    ```bash
    cat .venv1/pyvenv.cfg
    cat .venv2/pyvenv.cfg
    ```

    The relevant setting is:

    - `include-system-site-packages = true`: Allows access to globally installed packages.
    - `include-system-site-packages = false`: Isolates the environment from globally installed packages (default).

    The former configuration can be established during creation:

    ```bash
    python -m venv --system-site-packages .venv1
    python -m venv .venv2
    ```

    Compare their module search paths without activating either environment:

    ```bash
    .venv1/bin/python -m site
    .venv2/bin/python -m site
    ```

    Other possible explanations include differences in locally installed packages, `PYTHONPATH` or `.pth` files.

    Activation primarily modifies shell environment variables. Package visibility is determined by the selected interpreter's configuration and module search path (`sys.path`), independently of activation.

### A.2. Portability

A copied virtual environment has valid package files but its console scripts fail. Explain why rebuilding is preferable.

??? success "Answer"

    Virtual environments are generally not portable. Console scripts installed by `pip` typically contain an absolute shebang pointing to the original virtual environment's Python interpreter.

    Inspect the shebang of an affected script:

    ```bash
    head -n 1 .venv/bin/mkdocs
    ```

    If the original interpreter path no longer exists, execution fails even though the package files remain intact.

    Rebuilding the environment is preferable to manually correcting shebangs because other scripts, activation files, symbolic links and configuration files may also reference the original location.

    Recreate the environment from a dependency specification after removing or renaming the copied environment:

    ```bash
    python3 -m venv .venv
    .venv/bin/python -m pip install -r requirements.txt
    ```

    This regenerates environment-specific paths and ensures that dependencies are installed consistently.

    Verify the rebuilt environment:

    ```bash
    .venv/bin/python -m pip check
    .venv/bin/mkdocs --version
    ```

## B. Command Knowledge

### B.1. Interpreter-bound installation

A shell resolves pip and python to different environments. Install a package into a specific environment without activation and verify it.

??? success "Answer"

    When `pip` and `python` resolve to different environments, invoking `pip` directly may install packages into the wrong environment.

    Inspect the current executable paths:

    ```bash
    command -v python
    command -v pip
    pip --version
    python -m pip --version
    ```

    Install the package using the intended environment's interpreter without activating it:

    ```bash
    .venv/bin/python -m pip install requests
    ```

    Verify the installation, version and package location:

    ```bash
    .venv/bin/python -m pip show requests
    .venv/bin/python -c "import requests; print(requests.__version__); print(requests.__file__)"
    ```

    The package location should point inside `.venv`.

    Using `python -m pip` with an explicit interpreter path ensures that the intended Python environment runs `pip`, independently of shell activation and executable resolution.

### B.2. Dependency evidence

Compare `pip freeze`, `pip check` and an application test suite as evidence of reproducibility.

??? success "Answer"

    The three mechanisms provide complementary evidence of reproducibility:

    | Mechanism | Evidence provided | Limitation |
    | --- | --- | --- |
    | `pip freeze` | Records installed packages and their versions. | Does not guarantee dependency compatibility or application functionality. |
    | `pip check` | Verifies that installed packages satisfy their declared dependencies. | Does not detect all runtime incompatibilities or application errors. |
    | Application test suite | Verifies application behaviour in the recreated environment. | Covers only the functionality and scenarios tested. |

    A reproducibility validation procedure would be:

    ```bash
    # Record dependencies
    .venv/bin/python -m pip freeze > requirements.txt

    # Recreate the environment
    python3 -m venv .venv-test
    .venv-test/bin/python -m pip install -r requirements.txt

    # Verify dependency compatibility
    .venv-test/bin/python -m pip check

    # Verify application behaviour (assuming pytest is installed)
    .venv-test/bin/python -m pytest
    ```

    Reproducibility also depends on factors not captured by `pip freeze`, such as the Python version, operating system, system libraries and environment variables.

    None of the three mechanisms independently guarantees reproducibility. Together, they provide evidence of dependency reconstruction, dependency consistency and functional equivalence.

## C. Output Interpretation

### C.1. Conflicting indicators

`VIRTUAL_ENV=/project/.venv`, `sys.prefix=/usr`, `sys.base_prefix=/usr`. Explain the apparent contradiction.

??? success "Answer"

    `VIRTUAL_ENV` is a shell environment variable typically set during virtual environment activation. It does not determine which Python interpreter is executed.

    The values indicate that:

    - `VIRTUAL_ENV=/project/.venv`: The shell contains a reference to a virtual environment.
    - `sys.prefix=/usr`: Python is using the system installation prefix.
    - `sys.base_prefix=/usr`: The base interpreter also belongs to the system installation.

    Since `sys.prefix == sys.base_prefix`, the running interpreter is not operating within a standard virtual environment.

    Possible causes include an incorrect `PATH`, a shell alias, a stale environment variable or explicit invocation of the system interpreter.

    Diagnose the discrepancy:

    ```bash
    echo "$VIRTUAL_ENV"
    type -a python
    echo "$PATH"
    python -c "import sys; print(sys.executable)"
    ```

    Bypass shell resolution and verify the intended interpreter directly:

    ```bash
    /project/.venv/bin/python -c "import sys; print(sys.prefix, sys.base_prefix)"
    ```

    The apparent contradiction arises because shell activation state and Python runtime configuration are independent. `VIRTUAL_ENV` alone is not reliable evidence that Python is running inside a virtual environment.

### C.2. Unactivated execution

`VIRTUAL_ENV` is unset, `sys.prefix=/project/.venv` and `sys.base_prefix=/usr`. Infer runtime and shell state.

??? success "Answer"

    The values indicate that:

    - `VIRTUAL_ENV` is unset: There is no shell environment variable indicating virtual environment activation.
    - `sys.prefix=/project/.venv`: Python is operating within the specified virtual environment.
    - `sys.base_prefix=/usr`: The virtual environment is based on the system Python installation.

    Since `sys.prefix != sys.base_prefix`, the running interpreter is operating within a virtual environment.

    This can occur by invoking the interpreter directly without activating the environment:

        /project/.venv/bin/python

    Although the shell is likely not activated, the absence of `VIRTUAL_ENV` alone does not conclusively establish its state, since the variable could have been manually unset.

    Activation is not a prerequisite for using a virtual environment. Runtime isolation is determined by the interpreter's configuration, not by the presence of `VIRTUAL_ENV`.

## D. Practical Application

### D.1. Clean rebuild

Design a reproducibility test that does not alter the working environment.

??? success "Answer"

    Reproducibility can be tested by recreating the environment independently without modifying the existing virtual environment.

    - Record the current environment

    ```bash
    .venv/bin/python --version
    .venv/bin/python -m pip freeze > /tmp/repro-requirements.txt
    ```

    - Create an isolated test environment

    ```bash
    TEST_ENV=$(mktemp -d)
    .venv/bin/python -m venv "$TEST_ENV"
    "$TEST_ENV/bin/python" -m pip install -r /tmp/repro-requirements.txt
    ```

    - Validate the recreated environment

    ```bash
    "$TEST_ENV/bin/python" -m pip check
    "$TEST_ENV/bin/python" -m pip freeze
    ```

    Compare the installed dependencies:

    ```bash
    "$TEST_ENV/bin/python" -m pip freeze | diff -u /tmp/repro-requirements.txt -
    ```

    -  Verify application functionality

    For an MkDocs project, build into a separate output directory:

    ```bash
    "$TEST_ENV/bin/python" -m mkdocs build --strict --site-dir "$TEST_ENV/site"
    ```

    - Clean up

    ```bash
    rm -rf "$TEST_ENV"
    rm /tmp/repro-requirements.txt
    ```

    This procedure tests dependency reconstruction, dependency consistency and application functionality without modifying the original virtual environment or build directory.

    Successful reproduction provides evidence of reproducibility under the current system conditions, but does not guarantee portability across different operating systems or Python versions.

### D.2. Tracked environment

A .venv directory was committed before .gitignore was added. Stop tracking it without deleting local files.

??? success "Answer"

    Adding `.venv/` to `.gitignore` does not stop Git from tracking previously committed files.

    Ensure that `.gitignore` contains:

    ```gitignore
    .venv/
    ```

    Remove the directory from the Git index without deleting local files:

    ```bash
    git rm -r --cached -- .venv/
    ```

    Verify that the directory is no longer tracked, remains locally available and is ignored:

    ```bash
    git ls-files -- .venv/
    ls -ld .venv/
    git status --short --ignored
    ```

    The first command should return no output, while the last should include `!! .venv/` alongside the staged deletions.

    Commit the changes:

    ```bash
    git add .gitignore
    git commit -m "Stop tracking virtual environment"
    ```

    The `--cached` option removes files from the index while preserving them in the working tree.

    Previously committed `.venv` files remain in Git history. Removing them from historical commits would require rewriting history.

## E. Troubleshooting

### E.1. Wrong package location

An import fails after pip reports successful installation. Diagnose the mismatch without reinstalling globally.

??? success "Answer"

    A successful `pip install` does not guarantee that the package was installed into the environment used by the running Python interpreter.

    - Compare executable paths and environments

    ```bash
    command -v python
    command -v pip
    pip --version
    python -m pip --version
    ```

    -  Inspect package visibility

    ```bash
    pip show requests
    python -m pip show requests
    python -c "import sys; print(sys.executable); print(sys.path)"
    ```

    If the package is visible to `pip` but not to `python -m pip`, an environment mismatch is likely.

    -  Correct the mismatch

    Install the package into the intended virtual environment, if missing:

    ```bash
    .venv/bin/python -m pip install requests
    ```

    Verify the import and package location:

    ```bash
    .venv/bin/python -c "import requests; print(requests.__file__)"
    ```

    If the import still fails, investigate differences between the distribution name and import name (e.g. `Pillow` and `PIL`), missing dependencies or local files shadowing the package.

    The objective is to identify and correct the mismatch rather than reinstall the package globally.
