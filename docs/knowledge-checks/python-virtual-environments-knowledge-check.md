---
description: Assess your understanding of Python virtual environments, interpreter selection, shell activation, dependency management and Git integration.
---

# Python Virtual Environments – Knowledge Check

This knowledge check accompanies the blog post [Python Virtual Environments: Beyond the Basics](../blog/posts/virtual-environments-beyond-the-activation-command.md).

## A. Conceptual Understanding

### A.1. Dependency Isolation

Project A requires NumPy 1.26, whereas Project B requires NumPy 2.2.

Why would installing both versions into the same Python environment be problematic? How do virtual environments address this problem?

??? success "Answer"

    A standard Python environment normally maintains only one installed version of a particular package.

    Installing a different version of NumPy could therefore replace the existing version and break one of the projects.

    Separate virtual environments allow each project to maintain its own installed dependencies and package versions without interfering with the other project.

### A.2. Shell Activation

What happens when a Python virtual environment is activated?

Does activation modify the system-wide Python installation?

??? success "Answer"

    Activation:

    - Prepends the virtual environment's `bin` directory to `PATH`.
    - Sets the `VIRTUAL_ENV` environment variable.
    - Typically modifies the terminal prompt.

    Consequently, commands such as `python` and `pip` normally resolve to executables associated with the virtual environment.

    Activation does not modify the system-wide Python installation. It modifies the environment of the current shell session.

### A.3. Package Isolation and Configuration

What is the purpose of the following setting in `pyvenv.cfg`?

```text
include-system-site-packages = false
```

Does this setting provide complete operating system isolation?

??? success "Answer"

    The setting prevents the virtual environment from automatically accessing the base Python installation's site-packages.

    Project dependencies must therefore normally be installed separately, even if they are already installed system-wide.

    This improves dependency isolation.

    However, a virtual environment does not provide complete operating system isolation. It is not equivalent to a container or a virtual machine.

### A.4. VS Code Interpreter Selection

What is the difference between selecting a Python interpreter in Visual Studio Code and activating a virtual environment in the terminal?

??? success "Answer"

    Interpreter selection determines which Python interpreter the VS Code Python extension uses for operations such as running and debugging Python files.

    Terminal activation modifies the environment of the current shell session.

    VS Code may automatically activate the selected environment when a new integrated terminal is opened, depending on its configuration.

    Nevertheless, interpreter selection and terminal activation are distinct mechanisms and should be verified separately.

### A.5. Dependency Reproducibility

Why should a project's `requirements.txt` file normally be committed to Git, whereas its `.venv` directory should not?

Does using identical package versions guarantee identical application behaviour on different systems?

??? success "Answer"

    The `.venv` directory contains installed dependencies, executables and potentially platform-specific components.

    These files can normally be recreated and should not be shared through version control.

    The `requirements.txt` file records the project's dependency requirements and allows other developers to recreate an appropriate environment.

    Identical package versions improve reproducibility but do not guarantee identical behaviour across different:

    - Python versions.
    - Operating systems.
    - Hardware architectures.
    - System libraries.

## B. Command Knowledge

### B.1. Virtual Environment Lifecycle

Provide the commands required to:

1. Create a virtual environment named `.venv`.
2. Activate it.
3. Deactivate it.
4. Execute `script.py` using its interpreter without activating it.

??? success "Answer"

    **Creation**

    ```bash
    python3 -m venv .venv
    ```

    **Activation**

    ```bash
    source .venv/bin/activate
    ```

    **Deactivation**

    ```bash
    deactivate
    ```

    **Direct interpreter execution**

    ```bash
    .venv/bin/python script.py
    ```

    Activation is a convenience rather than a requirement for using a virtual environment.

### B.2. Interpreter and Shell Inspection

Provide commands to inspect:

1. How the shell resolves `python3`.
2. The executable of the running Python interpreter.
3. The current and base Python prefixes.
4. The `VIRTUAL_ENV` environment variable.
5. The executable search path.

??? success "Answer"

    ```bash
    command -v python3
    python3 -c "import sys; print(sys.executable)"
    python3 -c "import sys; print(sys.prefix, sys.base_prefix)"
    echo "$VIRTUAL_ENV"
    echo "$PATH"
    ```

    The Python runtime attributes describe the interpreter and environment actually being used.

    The shell environment variables describe the shell's configuration.

### B.3. Package Inspection

Which commands would you use to:

1. Identify the pip version and installation location.
2. List installed packages.
3. Inspect the metadata of a particular package.
4. Identify outdated packages.
5. Check for missing or incompatible declared dependencies.

??? success "Answer"

    ```bash
    python -m pip --version
    python -m pip list
    python -m pip show package-name
    python -m pip list --outdated
    python -m pip check
    ```

    Invoking pip through Python ensures that pip runs under the specified interpreter.

    The interpreter itself must still be selected correctly.

## C. Output Interpretation

For the following interpreter scenarios, assume that:

- The project directory is `/home/user/project`.
- The virtual environment is `/home/user/project/.venv`.
- The base Python installation is located under `/usr`.
- Commands are executed from the project root.
- No unusual shell or Python configuration overrides are present.

### C.1. Interpreter Execution Scenarios

Complete the following table.

For each scenario, determine the expected values of `sys.prefix`, `sys.base_prefix` and `VIRTUAL_ENV`.

| Shell state | Command | `sys.prefix` | `sys.base_prefix` | `VIRTUAL_ENV` |
| --- | --- | --- | --- | --- |
| Activated | `python3` | ? | ? | ? |
| Activated | `/usr/bin/python3` | ? | ? | ? |
| Deactivated | `.venv/bin/python` | ? | ? | ? |
| Deactivated | `python3` | ? | ? | ? |

Which scenarios execute Python inside the virtual environment?

??? success "Answer"

    For readability, `PROJECT` represents `/home/user/project`.

    | Shell state | Command | `sys.prefix` | `sys.base_prefix` | `VIRTUAL_ENV` |
    | --- | --- | --- | --- | --- |
    | Activated | `python3` | `PROJECT/.venv` | `/usr` | `PROJECT/.venv` |
    | Activated | `/usr/bin/python3` | `/usr` | `/usr` | `PROJECT/.venv` |
    | Deactivated | `.venv/bin/python` | `PROJECT/.venv` | `/usr` | Not set |
    | Deactivated | `python3` | `/usr` | `/usr` | Not set |

    Python runs inside the virtual environment in the first and third scenarios.

    The decisive factor is the interpreter being executed, not the shell's activation state.

    For a standard `venv` environment, the following expression detects execution inside the environment:

    ```python
    sys.prefix != sys.base_prefix
    ```

### C.2. Shell Command Resolution

Consider the following abbreviated output from `echo "$PATH"`:

```text
/home/user/project/.venv/bin:/usr/local/bin:/usr/bin:/bin
```

Both the virtual environment and `/usr/bin` contain an executable named `python3`.

Which executable will normally be selected when running `python3`?

What happens if `/usr/bin/python3` is executed explicitly?

??? success "Answer"

    The shell searches the directories in `PATH` in order.

    Consequently, the following executable will normally be selected:

    ```text
    /home/user/project/.venv/bin/python3
    ```

    Explicitly executing `/usr/bin/python3` bypasses the normal `PATH` search and runs the system interpreter.

### C.3. Dependency Version Constraints

Consider the following requirements:

```text
package-a==2.5.0
package-b>=2.5.0
package-c>2.5.0
package-d~=2.5.0
```

Determine whether versions 2.5.0, 2.5.4, 2.6.0 and 3.0.0 satisfy each requirement.

??? success "Answer"

    | Requirement | 2.5.0 | 2.5.4 | 2.6.0 | 3.0.0 |
    | --- | --- | --- | --- | --- |
    | `==2.5.0` | Yes | No | No | No |
    | `>=2.5.0` | Yes | Yes | Yes | Yes |
    | `>2.5.0` | No | Yes | Yes | Yes |
    | `~=2.5.0` | Yes | Yes | No | No |

    The compatible release constraint `~=2.5.0` is equivalent to:

    ```text
    >=2.5.0, ==2.5.*
    ```

    Exact version pinning reduces uncertainty when recreating dependencies.

### C.4. Git Exclusion Verification

Consider the following commands and their output:

```bash
git check-ignore -v .venv/
```

```text
.gitignore:12:.venv/    .venv/
```

```bash
git ls-files -- .venv/
```

No output is produced.

```bash
git status --short --ignored
```

```text
!! .venv/
```

What does each result establish?

??? success "Answer"

    The first result identifies the exclusion rule on line 12 of `.gitignore`.

    The absence of output from `git ls-files` establishes that no files within `.venv/` are currently present in the Git index.

    The `!!` status indicates that the directory is ignored.

    Together, these results confirm that the virtual environment is correctly excluded from version control in the current repository state.

    They do not establish whether virtual environment files were committed previously.

## D. Practical Application

### D.1. Installing Dependencies Without Activation

An existing virtual environment is located in `.venv/`.

Without activating it:

1. Install MkDocs Material.
2. Verify its installation location.
3. Check dependency consistency.

??? success "Answer"

    ```bash
    .venv/bin/python -m pip install mkdocs-material
    .venv/bin/python -m pip show mkdocs-material
    .venv/bin/python -m pip check
    ```

    Inspect the `Location` field in the output of `pip show`.

    It should correspond to the intended virtual environment's site-packages directory.

    Using the interpreter explicitly removes ambiguity about which Python environment receives the package.

### D.2. Exporting and Restoring Dependencies

You have completed the initial configuration of a Python project and want another developer to recreate its dependencies.

Describe the process on both machines.

??? success "Answer"

    **Original machine**

    Activate the intended virtual environment:

    ```bash
    source .venv/bin/activate
    ```

    Export its installed packages:

    ```bash
    python -m pip freeze > requirements.txt
    ```

    Review the generated file before committing it:

    ```bash
    cat requirements.txt
    git add requirements.txt
    git diff --cached -- requirements.txt
    ```

    Commit and share the requirements file through the repository.

    **Second machine**

    After obtaining the project files, create a fresh virtual environment:

    ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    ```

    Restore the dependencies:

    ```bash
    python -m pip install -r requirements.txt
    python -m pip check
    ```

    Finally, run the project's tests to verify application functionality.

    Note that `pip freeze` records installed packages, including transitive dependencies, rather than identifying only the project's direct dependencies.

    The `>` operator overwrites an existing destination file.

### D.3. Configuring VS Code

A Python project already contains a virtual environment in `.venv/`.

Configure Visual Studio Code to use the project's interpreter and verify that both the editor and integrated terminal use the intended environment.

??? success "Answer"

    1. Open the project directory in Visual Studio Code.
    2. Ensure that the Microsoft Python extension is installed.
    3. Open the Command Palette using `Ctrl+Shift+P`.
    4. Select `Python: Select Interpreter`.
    5. Select the interpreter located at `.venv/bin/python`.

    Create a Python verification script:

    ```python
    import sys

    print(sys.executable)
    print(sys.prefix)
    print(sys.base_prefix)
    ```

    Run the script using the Python extension.

    Then open a new integrated terminal and execute:

    ```bash
    python3 -c "import sys; print(sys.executable, sys.prefix, sys.base_prefix)"
    ```

    Compare the results.

    Both should identify the intended virtual environment.

    If the terminal uses the system interpreter, activate the environment manually:

    ```bash
    source .venv/bin/activate
    ```

    Repeat the verification.

### D.4. Removing a Tracked Virtual Environment

A virtual environment was accidentally committed to Git before the `.venv/` exclusion rule was added to `.gitignore`.

Remove it from version control without deleting the local environment.

??? success "Answer"

    Ensure that `.gitignore` contains:

    ```gitignore
    .venv/
    ```

    Confirm that environment files are currently tracked:

    ```bash
    git ls-files -- .venv/
    ```

    Remove them from the Git index while retaining their local copies:

    ```bash
    git rm -r --cached .venv/
    ```

    Stage the ignore rule if it was modified:

    ```bash
    git add .gitignore
    ```

    Review the staged changes:

    ```bash
    git diff --cached --stat
    git status --short --ignored
    ```

    Previously committed environment files should appear as staged deletions.

    Commit the reviewed changes:

    ```bash
    git commit -m "Stop tracking the virtual environment"
    ```

    **Verification**

    ```bash
    ls -ld .venv
    git ls-files -- .venv/
    git status --short --ignored
    ```

    The directory should still exist locally, no environment files should be listed in the index, and `.venv/` should be reported as ignored.

    This procedure does not remove environment files from previous commits.

## E. Troubleshooting

### E.1. Package Installed but Cannot Be Imported

You successfully installed a package using `pip install`, but running a Python script produces:

```text
ModuleNotFoundError: No module named 'requests'
```

How would you determine whether the package was installed into the wrong Python environment?

??? success "Answer"

    **Possible cause**

    The pip executable used for installation may belong to a different Python environment from the interpreter executing the script.

    **Diagnosis**

    ```bash
    pip --version
    python3 -c "import sys; print(sys.executable)"
    python3 -m pip --version
    python3 -m pip show requests
    ```

    Compare the interpreter and package installation locations.

    **Resolution**

    If the package is missing from the intended project environment, install it explicitly:

    ```bash
    .venv/bin/python -m pip install requests
    ```

    **Verification**

    ```bash
    .venv/bin/python -c "import requests; print(requests.__file__)"
    ```

    The output should identify the package inside the intended environment.

    Ensure that the application is also executed using that interpreter.

### E.2. Virtual Environment Apparently Disappears

After closing a terminal and opening a new one, the `(.venv)` prefix is no longer displayed and previously installed project packages cannot be imported.

Has the virtual environment been deleted?

How would you investigate and restore the previous working environment?

??? success "Answer"

    Closing a terminal discards its shell activation state.

    It does not normally delete the virtual environment or its installed packages.

    **Diagnosis**

    ```bash
    ls -ld .venv
    echo "$VIRTUAL_ENV"
    ```

    If the directory exists but the activation variable is unset, the environment may simply be inactive.

    **Resolution**

    ```bash
    source .venv/bin/activate
    ```

    **Verification**

    ```bash
    python -c "import sys; print(sys.executable)"
    python -m pip list
    ```

    There is no need to recreate an existing functional virtual environment.

### E.3. Dependency Conflict After an Upgrade

After upgrading a package, an application that previously worked begins to fail.

How would you investigate the problem and recover a known-good dependency configuration?

??? success "Answer"

    **Diagnosis**

    First, verify that the intended interpreter is being used.

    Inspect installed packages and their declared dependencies:

    ```bash
    python -m pip list
    python -m pip show package-name
    python -m pip check
    ```

    Review the project's requirements file and identify any relevant dependency changes.

    **Resolution**

    If a known-good requirements file exists, create a separate environment for testing:

    ```bash
    python3 -m venv .venv-recovery
    .venv-recovery/bin/python -m pip install -r requirements.txt
    ```

    Avoid blindly upgrading or downgrading unrelated packages.

    **Verification**

    ```bash
    .venv-recovery/bin/python -m pip check
    ```

    Run the application's tests using the recovery environment.

    A successful `pip check` confirms declared dependency consistency, not application correctness.

    Replace the original environment only after confirming that the recovered configuration works.

    Ensure that temporary recovery environments are also excluded from version control.
