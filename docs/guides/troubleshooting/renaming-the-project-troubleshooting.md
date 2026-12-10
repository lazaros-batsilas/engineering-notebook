## Troubleshooting and Diagnostics
### Renaming the repository

### A.1. The Local Repository Still Points to the Previous Remote URL

After renaming the repository on GitHub, the local Git configuration may still contain the original repository URL.

Inspect the configured remote URLs:

```bash
git remote -v
```

Update the URL associated with `origin`:

```bash
git remote set-url origin git@github.com:lazaros-batsilas/engineering-notebook.git
```

Verify the updated configuration:

```bash
git remote -v
```

GitHub generally redirects requests from the previous repository URL to the renamed repository. However, relying on this redirection is not recommended as a permanent solution.

Updating the remote URL does not modify the local commit history, branches or working tree.

There is no need to clone the repository again.

### A.2. The Renamed Remote Repository Is Inaccessible

Even after updating the remote URL, Git may fail to communicate with the renamed repository.

First, inspect the configured URL:

```bash
git remote -v
```

Verify SSH authentication:

```bash
ssh -T git@github.com
```

Query the remote repository directly:

```bash
git ls-remote origin
```

Possible causes include:

- An incorrect repository name or owner in the remote URL.
- SSH authentication problems.
- Insufficient repository access permissions.
- Network connectivity problems.

Successful SSH authentication establishes that GitHub recognizes the SSH credentials, but does not necessarily establish access to a particular repository.

The `git ls-remote origin` command provides a more specific verification of repository accessibility.


### A.3. Recreating the Virtual Environment Fails

Before recreating the environment, verify that Python and the requirements file are available:

```bash
python3 --version
ls -l requirements.txt
```

Deactivate the existing environment if it is still active.

Ensure that the backup destination does not already exist before executing the following commands:

```bash
mv .venv .venv-bk
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Verify the newly created environment:

```bash
command -v python
python -m pip --version
python -m pip check
```

The `pip check` command verifies whether installed packages have missing or incompatible dependencies.

If environment creation fails, inspect the reported Python or operating system error. On some Linux distributions, the package providing virtual environment support may need to be installed separately.

If dependency installation fails, investigate the reported package, version or connectivity problem.

Retain the backup until the new environment has been successfully verified.

!!! note
    Restoring the previous virtual environment under the renamed project directory does not necessarily resolve its outdated absolute paths.

### A.4. VS Code Uses the Previous Python Interpreter

After renaming the project and recreating the virtual environment, VS Code may continue to reference an outdated Python interpreter.

Open the renamed project directory:

```bash
code .
```

Open the Command Palette using `Ctrl + Shift + P` and select:

```text
Python: Select Interpreter
```

Select the interpreter located within the newly created virtual environment:

```text
.venv/bin/python
```

Open a new integrated terminal and verify the interpreter:

```bash
command -v python
python -c "import sys; print(sys.executable)"
```

The displayed interpreter path should correspond to the renamed project directory and its new virtual environment.

If the problem persists, reload the VS Code window using:

```text
Developer: Reload Window
```

Selecting a Python interpreter and activating a virtual environment in a terminal are related but distinct operations. Existing terminals may need to be closed and recreated.

### A.5. Python Commands Are Missing from the VS Code Command Palette

After reopening the renamed project, commands such as `Python: Select Interpreter` may no longer be available.

Inspect the installed VS Code extensions:

```bash
code --list-extensions
```

Verify whether the Microsoft Python extension is installed:

```bash
code --list-extensions | grep -Fx 'ms-python.python'
```

If the extension is installed, verify that it is enabled for the current workspace.

If it is missing, install it:

```bash
code --install-extension ms-python.python
```

Reload the VS Code window and repeat the interpreter selection procedure.

An installed extension is not necessarily enabled or active in every workspace.


### A.6. The Website Fails to Build After the Migration

The migration may introduce invalid links, incorrect configuration values or missing dependencies.

First, verify that MkDocs is available in the selected Python environment:

```bash
python -m mkdocs --version
python -m pip check
```

Obtain detailed build diagnostics:

```bash
python -m mkdocs build --strict --verbose
```

Review the modifications introduced during the migration:

```bash
git diff --stat
git diff
```

Possible causes include:

- Incorrectly updated Markdown links.
- Invalid YAML configuration.
- Missing Python dependencies.
- Incorrect file paths.
- Unintended substitutions.

Resolve the reported issues and repeat the strict build:

```bash
python -m mkdocs build --strict
```

Invoking MkDocs through `python -m mkdocs` ensures that it runs using the Python interpreter resolved by the current shell.

### A.7. Local and Remote Repository States Are Inconsistent

After renaming the project and publishing the migration changes, verify that the local branch and remote repository remain synchronized.

Inspect the remote configuration and upstream relationship:

```bash
git remote -v
git branch -vv
```

Refresh the remote-tracking references:

```bash
git fetch origin
```

Measure branch divergence:

```bash
git rev-list --left-right --count origin/main...main
```

Expected output after successfully publishing all intended commits:

```text
0    0
```

This confirms that the local branch and its freshly updated remote-tracking reference point to the same commit.

It does not establish that the working tree is clean or that the website has been deployed.

Verify the working tree separately:

```bash
git status
```

### A.8. Final Migration Verification

A successful project rename involves more than updating the repository name.

The following checklist summarizes the different verification layers:

| Layer | Verification |
| --- | --- |
| Remote repository | Verify the new repository name and accessibility. |
| Git configuration | Verify the updated remote URL. |
| Local filesystem | Verify the renamed project directory. |
| Git repository | Verify that history and repository configuration remain intact. |
| Python environment | Verify the interpreter and installed dependencies. |
| VS Code | Verify the selected interpreter and required extensions. |
| Documentation | Review remaining references to the previous project name. |
| Website configuration | Verify the site name, repository URL and related settings. |
| Website functionality | Perform a strict build and inspect the rendered website. |
| Repository synchronization | Verify branch divergence after publishing the changes. |

The migration is complete when all relevant layers consistently reflect the new project identity and continue to function as intended.

Historical references to the previous project name may be intentionally retained.

This article accompanies the blog post [Renaming the Project](../../blog/posts/renaming-the-project.md)