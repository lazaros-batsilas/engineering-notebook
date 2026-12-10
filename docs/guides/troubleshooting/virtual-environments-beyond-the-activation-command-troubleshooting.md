## Troubleshooting and Diagnostics
### Python Virtual Environments

### A.1. Identifying the Active Interpreter

When a script fails or a package cannot be imported, first identify which Python interpreter is actually running. The terminal prompt alone is not sufficient.

```bash
which python3
python3 -c "import sys; print(sys.executable, sys.prefix, sys.base_prefix)"
echo "$VIRTUAL_ENV"
echo "$PATH"
```

For a more readable comparison, run [verify_environment.py](../virtual-environments-beyond-the-activation-command-guide.md#23-python-prefixes-and-interpreter-initialization) from VS Code and the terminal.

A difference between sys.prefix and sys.base_prefix indicates that Python is running within a standard venv environment. The VIRTUAL_ENV environment variable, by contrast, indicates whether a virtual environment has been activated in the shell. An unset value does not necessarily mean that Python is running outside a virtual environment, since a virtual environment's interpreter can be invoked directly without prior activation.

See [Appendix A](../virtual-environments-beyond-the-activation-command-guide.md#appendix-a-python-interpreter-and-prefix-comparison-tables) for all eight execution scenarios.

### A.2. Resolving Common Environment Problems

If the VS Code terminal uses the wrong interpreter, check `Python: Select Interpreter`, open a new integrated terminal and verify the interpreter again. For this the Python extension from Microsoft is required. If necessary, activate the existing environment manually from the project root:

```bash
source .venv/bin/activate
which python
python -m pip --version
```

If a package is missing, check `python -m pip list` before installing it into the intended environment. Closing a terminal does not delete the environment; use `source .venv/bin/activate` again when needed.

### A.3. Shell Activation and Environment Persistence

Two common sources of confusion are a prompt displaying `(.venv)` while Python runs outside the environment, and the apparent disappearance of the environment after closing a terminal.

In the first case, an explicitly invoked system interpreter or overridden command resolution may bypass the activated environment. Compare these commands in an activated terminal (alternatively, you can use `verify_environment.py` in [Section 2.3](../virtual-environments-beyond-the-activation-command-guide.md#23-python-prefixes-and-interpreter-initialization)):

[Appendix A](../virtual-environments-beyond-the-activation-command-guide.md#appendix-a-python-interpreter-and-prefix-comparison-tables) contains the expected values for different scenaria.

```bash
python3 -c "import sys; print(sys.executable, sys.prefix, sys.base_prefix)"
/usr/bin/python3 -c "import sys; print(sys.executable, sys.prefix, sys.base_prefix)"
```

Note that closing the terminal discards the shell's activation state, not the virtual environment or its installed packages. Check that the directory exists and reactivate it (the -l flag means long format, while -d displays the directory entry itself rather than its contents)

```bash
ls -ld .venv
source .venv/bin/activate
python -m pip list
```

There is no need to recreate an existing environment unless it is missing, damaged or incompatible with the current system.

### A.4. Dependency Installation and Version Conflicts

| Symptom | Possible cause | Corrective action |
|---|---|---|
| `pip install requirements.txt` fails | Missing `-r` option | Use `python -m pip install -r requirements.txt`. |
| Developers install different versions | Flexible version constraints | Review constraints; use exact pins where required. |
| Installation reports conflicts or an application fails after an upgrade | Incompatible dependencies or application-level incompatibility | Inspect installed versions and declared requirements before changing packages. |

Run the following commands in the intended environment:

```bash
python -m pip list
python -m pip freeze
python -m pip check
python -m pip show package-name
```

Replace `package-name` with the relevant package. A constraint such as `example-package>=2.4.0` permits both 2.4.0 and 3.0.0; `example-package==2.4.0` requires exactly 2.4.0. A single equals sign is not valid exact-version syntax.

After reviewing the requirements file, restore dependencies using:

```bash
python -m pip install -r requirements.txt
python -m pip check
```

If installation fails, inspect the error for incompatible constraints, unsupported Python versions or unavailable distributions. If a known-good requirements file exists, consider recreating the environment in a fresh directory and testing it before replacing the old one. Avoid blindly upgrading all packages.

A successful `pip check` confirms declared dependency consistency, not application correctness. Run the project's tests as well.

### A.5. Git Tracking and Virtual Environment Exclusion

**Symptom:** Files inside `.venv` appear in Git even though the directory is listed in `.gitignore`.

**Investigation:**

```bash
git check-ignore -v .venv/
git ls-files -- .venv/
git status --short --ignored
```

**Likely cause:** Files were tracked before the ignore rule was added. If no ignore rule is reported, inspect `.gitignore` and the path. For tracked paths, `git check-ignore` normally suppresses output; `git check-ignore -v --no-index .venv/` can help inspect the rule independently of tracking.

**Solution:** Ensure `.venv/` is in `.gitignore`. Only if the directory is already tracked, remove its files from the index while retaining the local copies:

```bash
git rm -r --cached .venv/
git diff --cached --stat
```
The first command removes the virtual environment files from the Git index while retaining their local copies. Previously committed files will appear as staged deletions. The second command summarizes the staged changes, allowing the proposed removals to be reviewed before committing.

Review the staged changes and commit them together with the ignore rule if it was changed. This does not remove the files from earlier commits.

**Verification:** `git ls-files -- .venv/` should produce no output, and `git status --short --ignored` should report `!! .venv/` (alongside any other repository changes).

Note that this removes `.venv/` from subsequent committed snapshots, but does not remove it from previous commits or repository history.

This article accompanies the blog post [Virtual Environments Beyond the Activation Command](../../blog/posts/virtual-environments-beyond-the-activation-command.md)