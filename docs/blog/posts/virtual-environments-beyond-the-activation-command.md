---
date: 2026-11-27
categories:
  - Python
  - Dependency Management
---

# Python Virtual Environments: Beyond the Basics

I decided to start my Engineering Notebook journey with Python virtual environments. Before exploring more advanced technologies, I want to establish a solid understanding of the tools I will be using along the way.

Virtual environments are relatively straightforward. They allow each project to maintain its own Python environment and dependencies without interfering with the system-wide installation. Nevertheless, there are a few subtleties worth understanding.

<!-- more -->

## Developing an intuition

I find it helpful to distinguish between the system-wide Python interpreter and the project-specific interpreter. On my Linux system, these correspond to the following paths:

- `/usr/bin/python3`
- `~/Projects/engineering-notebook/.venv/bin/python`

We can invoke these executables explicitly or let the shell locate them through the `PATH` environment variable.

Activating a virtual environment prepends its `bin` directory to `PATH`, giving priority to the project-specific executables. The key takeaway is that activation is a convenience rather than a requirement. We can always explicitly invoke the project-specific interpreter even when the virtual environment is not activated.

```bash
~/Projects/engineering-notebook/.venv/bin/python -m <python module>
```

Three Python attributes help develop a clearer mental model:

- `sys.executable`: Which Python executable am I running?
- `sys.prefix`: Which environment is Python currently running in?
- `sys.base_prefix`: Which base Python installation is this environment based on?

On my system, `sys.base_prefix` is `/usr`, whereas `sys.prefix` is either `/usr` or `~/Projects/engineering-notebook/.venv`, depending on the interpreter being invoked. Note that both these values imply the existence of the `bin` folder.

I find `sys.base_prefix` less informative on its own. Its usefulness becomes apparent when comparing it with `sys.prefix`. If they differ, Python is running inside a virtual environment created with `venv`.

Another interesting detail is the `pyvenv.cfg` configuration file. In particular, the setting `include-system-site-packages = false` prevents the virtual environment from accessing the base installation's site-packages.

Although this means that project dependencies must be installed separately, even when they are already available system-wide, it provides better dependency isolation. Access to system-wide site-packages is disabled by default.

## Dependency management and version control

Invoking `pip` directly introduces a potential ambiguity: which Python installation does it belong to?

I consider it good practice to always use `python -m pip`. This ensures that pip runs under the same interpreter specified in the command, removing an unnecessary source of confusion.

Virtual environments are particularly useful when collaborating with other developers. Instead of sharing the environment itself, we can export its installed packages and their versions using `pip freeze` and save them in a `requirements.txt` file. Another developer can then create a fresh virtual environment and install the listed dependencies using pip.

I find this mechanism particularly appealing because of its simplicity and practical value.

The `.venv` directory itself should not be version-controlled. Instead, it should be excluded through `.gitignore`.

Since I had already generated a Python-specific `.gitignore` file when creating my repository, no additional configuration was necessary. While verifying this, I found the following Git commands particularly useful:

- `git check-ignore`
- `git ls-files`
- `git status --ignored`

## Python Environments and VS Code: A Troubleshooting Experience

Selecting an interpreter in VS Code is straightforward, provided the Python extension is installed.

Initially, I had not installed the Python extension, which explained why the interpreter selection feature was unavailable.

More importantly, selecting an interpreter in VS Code and invoking Python from a terminal are conceptually different operations. I prefer to verify which interpreter is actually running rather than rely entirely on the editor's configuration.

## Habits worth developing

There are a few practices I intend to follow throughout my projects:

- Verify the interpreter whenever the environment behaves unexpectedly.
- Always invoke pip through `python -m pip`.
- Exclude virtual environments from version control.
- Maintain an explicit record of project dependencies.

My main takeaway is that virtual environments do not require a particularly complicated mental model. Understanding interpreter selection, executable resolution and package isolation is enough to explain most of their everyday behavior.

More generally, I believe that understanding the mechanisms behind our development tools, rather than simply memorizing commands, makes troubleshooting considerably easier.

## Supplementary Documentation

- [Python Virtual Environments - Technical Guide](../../guides/virtual-environments-beyond-the-activation-command-guide.md)
- [Python Virtual Environments - Troubleshooting](../../guides/troubleshooting/virtual-environments-beyond-the-activation-command-troubleshooting.md)
- [Python Virtual Environments - Command Reference](../../guides/command-reference/virtual-environments-beyond-the-activation-command-commands.md)
- [Python Virtual Environments - Knowledge Check](../../knowledge-checks/virtual-environments-beyond-the-activation-command-knowledge-check.md)