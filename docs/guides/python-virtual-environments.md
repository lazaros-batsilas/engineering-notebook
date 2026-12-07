---
description: A practical guide to Python virtual environments, dependency management and project reproducibility.
---

# Python Virtual Environments: From Setup to Understanding

One of the fundamental aspects of establishing a reliable Python development environment is dependency management. As part of my journey towards technical mastery, I explored how Python virtual environments work, how they integrate with Visual Studio Code and Git, and how they contribute to project reproducibility.

## 1. Introduction

### 1.1 The Need for Virtual Environments

Different Python projects may require different packages or different versions of the same package.

For example, consider two projects with incompatible dependency requirements:

- Project A requires NumPy 1.26.
- Project B requires NumPy 2.2.

![dependency-conflict](../images/python-environments.png)

Installing both versions into the same Python environment would create a conflict.

Python virtual environments address this problem by providing isolated environments in which each project can maintain its own dependencies.

The main advantages are:

- Isolation of project dependencies.
- Prevention of package version conflicts between projects.
- Protection of the system-wide Python environment.
- Improved project reproducibility.
- Easier dependency management and collaboration.

Python provides the built-in `venv` module for creating lightweight virtual environments.

## 2. Under the Hood

### 2.1 Shell Activation and PATH

When a command is executed in a Linux terminal, the shell normally searches the directories specified in the `PATH` environment variable to locate the corresponding executable.

Activating a virtual environment prepends its `bin` directory to `PATH`.

Before activation, the shell may resolve Python to:

```text
/usr/bin/python3
```

After activation, it resolves Python to:

```text
/home/user/project/.venv/bin/python
```

The system-wide Python installation remains unchanged.

Activation also sets the `VIRTUAL_ENV` environment variable and typically modifies the terminal prompt.

Deactivation restores the previous shell configuration.

![Virtual environments and PATH](../images/python-environments-PATH.png)

### 2.2 Interpreter Selection in VS Code vs Terminal Activation

It is important to distinguish between selecting an interpreter in Visual Studio Code and activating a virtual environment in the terminal.

Interpreter selection determines which Python interpreter is used by the Python extension for operations such as running and debugging Python files.

Terminal activation, on the other hand, modifies the environment of the current shell session.

Visual Studio Code can automatically activate the selected virtual environment when a new integrated terminal is opened, depending on its configuration.

### 2.3 Python Prefixes and Interpreter Initialization

Python exposes several runtime attributes that help identify the interpreter and environment in use. The shell environment variable `VIRTUAL_ENV` provides additional information about activation.

| Attribute | Meaning |
|---|---|
| `sys.executable` | identifies the executable being used |
| `sys.prefix` | identifies the current Python environment's prefix |
| `sys.base_prefix` | identifies the underlying Python installation's prefix |
| `VIRTUAL_ENV` | indicates shell activation, not necessarily which interpreter is running |

To inspect these values we can save the following as `verify_environment.py` and run it in Python.

```python
import os
import site
import sys

print("Python version:", sys.version)
print("Python executable:", sys.executable)
print("Current prefix:", sys.prefix)
print("Base prefix:", sys.base_prefix)
print("Running inside venv:", sys.prefix != sys.base_prefix)
print("VIRTUAL_ENV:", os.environ.get("VIRTUAL_ENV"))
print("Package directories:", site.getsitepackages())
```

```bash
python3 verify_environment.py
.venv/bin/python verify_environment.py
/usr/bin/python3 verify_environment.py
```


This script outputs the following:

1. Python version and executable
2. Values for `prefix` and `base_prefix`
3. A check whether code is runnning inside a virtual environment
4. The value of the environmental `VIRTUAL_ENV`
5. Candidate package locations 

For convenience the values for executable, prefix and base_prefix can alternatively be obtained directly from the command line.

```bash
which python3
python3 -c "import sys; print(sys.executable, sys.prefix, sys.base_prefix)"
echo "$VIRTUAL_ENV"
```

Running these commands before and after activating the virtual environment helps clarify the meaning of these parameters and how activation affects them.

It is important to note that activating a virtual environment is not strictly necessary to use it. Instead, its Python interpreter can be executed directly:

```bash
.venv/bin/python
```

Therefore, there are three ways to invoke Python: 

- Execute `python3` and let the shell resolve the executable through `PATH`.
- Execute the virtual environment's interpreter directly: `.venv/bin/python`.
- Execute the system interpreter directly: `/usr/bin/python3`.

The tables in [Appendix A](#appendix-a-python-interpreter-and-prefix-comparison-tables) illustrate the values of the attributes for different activation scenarios and commands used to invoke Python.

### 2.4 The Virtual Environment Configuration File

Every standard `venv` environment contains a configuration file named `pyvenv.cfg`.

The configuration provides information about the underlying Python installation. Importantly it defines a flag which determines whether system-wide third-party packages should be accessible within the virtual environment.

```text
include-system-site-packages = false
```

By default, the flag is false and system-wide packages are not available within the project.

Python virtual environments do not, however, provide complete operating system isolation. Unlike containers or virtual machines, Python virtual environments primarily address Python interpreter and dependency management.

## 3. Practical How-to Guides

### 3.1 Creating, Activating and Deactivating Virtual Environments

From the root directory of a Python project, a virtual environment can be created using the following command:

```bash
python3 -m venv .venv
```

A common convention is to name the virtual environment `.venv`. The command creates this directory inside the project, containing Python executables or links to them, package installation directories, configuration files and activation scripts.

A simplified directory structure is shown below:

```text
project/
├── .venv/
│   ├── bin/
│   ├── include/
│   ├── lib/
│   └── pyvenv.cfg
└── ...
```

Deactivation does not delete the virtual environment or its installed dependencies. The environment can be activated again whenever required.

The following commands are useful:

| Command | Outcome |
|---|---|
| `python3 -m venv .venv` | Create a virtual environment |
| `source .venv/bin/activate` | Activate the virtual environment |
| `deactivate` | Deactivate the virtual environment |

### 3.2 Installing Packages

| Command | Outcome |
|---|---|
| `python -m pip install package-name` | Install the specified package |
| `python -m pip check` | Check for missing or incompatible declared dependencies |

### 3.3 Virtual Environments and Git

Virtual environments should generally not be committed to a Git repository.

They contain installed dependencies, executable files and potentially platform-specific components that can be recreated locally.

Instead, the virtual environment directory should be excluded by adding the following rule to the project's `.gitignore` file.

```gitignore
.venv/
```

The following commands are useful:

| Command | Outcome |
|---|---|
| `git check-ignore -v .venv/` | Identify the applicable exclusion rule |
| `git ls-files -- .venv/` | List tracked files inside the directory |
| `git status --short --ignored` | Display repository status, including ignored files |

Running `git check-ignore -v .venv/` identifies the exact rule in `.gitignore` responsible for excluding the `.venv/` directory. As an additional verification step, no output from `git ls-files -- .venv/` confirms that no files within the directory are tracked by Git. Finally, running `git status --short --ignored` and observing the output `!! .venv/` confirms that the directory is ignored.

!!! Note "Ignoring tracked files"
    An important distinction is that adding a directory to `.gitignore` does not automatically stop Git from tracking files that have already been committed. To stop tracking a previously tracked virtual environment while retaining its local files, remove it from the Git index:

    ```bash
    git rm -r --cached .venv/
    ```

### 3.4 Exporting and Restoring Dependencies

| Command | Outcome |
|---|---|
| `python -m pip freeze > requirements.txt` | Export installed packages in requirements format |
| `python -m pip install -r requirements.txt` | Install dependencies listed in the file |
| `python -m pip check` | Check dependency consistency |

To restore dependencies on another system, first create and activate a new virtual environment, then run the installation command above. The `-r` option tells pip to read requirements from the specified file. Note that `>` in the export command overwrites an existing file.

![Sharing dependencies](../images/python-environments-requirements.png)

### 3.5 Dependency Version Constraints

A requirements file may contain different types of version constraints:

| Example | Meaning |
|---|---|
| `package==2.5.0` | Exactly version 2.5.0 |
| `package>=2.5.0` | Version 2.5.0 or newer |
| `package>2.5.0` | Strictly newer than version 2.5.0 |
| `package~=2.5.0` | Compatible releases in the 2.5 series |

Exact version pinning reduces uncertainty when recreating a project's dependencies. However, identical package versions do not guarantee identical behaviour across different Python versions, operating systems, hardware architectures or system libraries.

The `requirements.txt` file should normally be committed to Git.

### 3.6 Configuring Virtual Environments in VS Code

To use the Python-specific development features in VS Code, install the Microsoft Python extension:

![Microsoft Python extension for VS Code](../images/python-extension-for-VSC.png)

Following installation, the interpreter can be selected as follows:

1. Open the project directory in Visual Studio Code.
2. Open the Command Palette using `Ctrl+Shift+P`.
3. Select `Python: Select Interpreter`.
4. Select the interpreter located at `.venv/bin/python`.

The resulting path should correspond to the intended Python environment.

## Conclusion

Python virtual environments are a fundamental component of reliable Python development.

By combining virtual environments with interpreter selection in Visual Studio Code, Git exclusion rules and documented dependencies, developers can establish a more isolated, maintainable and reproducible development workflow.

Understanding the underlying mechanisms, particularly the distinction between shell activation and interpreter initialization, is equally important for diagnosing problems and managing multiple Python projects effectively.

See also the following

- [Appendix B: Troubleshooting and Diagnostics](#appendix-b-troubleshooting-and-diagnostics)
- [Appendix C: ](#appendix-c-comprehensive-command-reference)

## Appendix A: Python Interpreter and Prefix Comparison Tables

The tables cover eight valid execution scenarios for the commands considered. The exact paths may differ on other systems. The command `python3` is used because `python` is not necessarily available outside a virtual environment on Linux. Assume commands are executed from the project root, with normal shell configuration and no Python path overrides. `PROJECT` represents the absolute project directory.

## Case I. No virtual environment has been created

| Attribute | `python3` | `/usr/bin/python3` |
|---|---|---|
| `sys.executable` | `/usr/bin/python3` | `/usr/bin/python3` |
| `sys.prefix` | `/usr` | `/usr` |
| `sys.base_prefix` | `/usr` | `/usr` |
| `VIRTUAL_ENV` | Not set | Not set |
| Running inside a virtual environment? | No | No |

Executing `.venv/bin/python` is not possible because the virtual environment does not exist.

## Case II. Virtual environment exists and is activated

Activation prepends `PROJECT/.venv/bin` to the shell's `PATH`.

| Attribute | `python3` | `.venv/bin/python` | `/usr/bin/python3` |
|---|---|---|---|
| `sys.executable` | `PROJECT/.venv/bin/python3` | `PROJECT/.venv/bin/python` | `/usr/bin/python3` |
| `sys.prefix` | `PROJECT/.venv` | `PROJECT/.venv` | `/usr` |
| `sys.base_prefix` | `/usr` | `/usr` | `/usr` |
| `VIRTUAL_ENV` | `PROJECT/.venv` | `PROJECT/.venv` | `PROJECT/.venv` |
| Running inside a virtual environment? | Yes | Yes | No |

**Important:** Explicitly executing `/usr/bin/python3` bypasses the virtual environment's interpreter even when the shell is activated.

## Case III. Virtual environment exists but is deactivated

Deactivation restores the previous `PATH` without deleting the virtual environment.

| Attribute | `python3` | `.venv/bin/python` | `/usr/bin/python3` |
|---|---|---|---|
| `sys.executable` | `/usr/bin/python3` | `PROJECT/.venv/bin/python` | `/usr/bin/python3` |
| `sys.prefix` | `/usr` | `PROJECT/.venv` | `/usr` |
| `sys.base_prefix` | `/usr` | `/usr` | `/usr` |
| `VIRTUAL_ENV` | Not set | Not set | Not set |
| Running inside a virtual environment? | No | Yes | No |

**The decisive factor is which Python interpreter is executed, not whether the virtual environment is activated.**


## Supplementary Documentation

This article accompanies the blog post [Virtual  Environments Beyond the Activation Command.](../blog/posts/virtual-environments-beyond-the-activation-command.md)

- [Troubleshooting and Diagnostics](troubleshooting/python-virtual-environments-troubleshooting.md)
- [Command Reference](command-reference/python-virtual-environments-commands.md)
