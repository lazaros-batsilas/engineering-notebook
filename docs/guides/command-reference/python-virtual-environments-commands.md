## Comprehensive Command Reference
### Python Virtual Environments

The following reference assumes Linux with a Bash-compatible shell and commands executed from the project root. Use `python3` before activation if `python` is unavailable. Package and script names are illustrative placeholders. Commands that install, remove or upgrade packages should be run only in the intended environment.

### B.1. Environment Lifecycle

| Command | Purpose |
|---|---|
| `pwd` | Display the current working directory |
| `python3 -m venv --help` | Display virtual environment creation options |
| `python3 -m venv .venv` | Create a virtual environment |
| `source .venv/bin/activate` | Activate it in the current shell |
| `deactivate` | Restore the previous shell configuration |
| `ls -la .venv` | Inspect the environment directory |
| `cat .venv/pyvenv.cfg` | Inspect the environment configuration |
| `.venv/bin/python --version` | Check the environment's Python version without activation |
| `.venv/bin/python script.py` | Execute a script without activation |
| `/usr/bin/python3 script.py` | Explicitly execute a script using system Python on this installation |

### B.2. Interpreter and Shell Diagnostics

| Command | Purpose |
|---|---|
| `python --version` | Display the selected Python version |
| `python3 --version` | Display the Python 3 version |
| `which python` | Locate the Python executable on PATH |
| `which python3` | Locate the Python 3 executable on PATH |
| `which pip` | Locate the pip executable on PATH |
| `command -v python3` | Inspect shell command resolution |
| `type -a python3` | Show matching commands, aliases or functions |
| `echo "$VIRTUAL_ENV"` | Inspect the shell activation variable |
| `echo "$PATH"` | Inspect the executable search path |
| `python -c "import sys; print(sys.executable)"` | Display the running Python executable |
| `python -c "import sys; print(sys.prefix, sys.base_prefix)"` | Compare runtime prefixes |
| `python -c "import sys; print(sys.prefix != sys.base_prefix)"` | Detect execution inside a standard venv |
| `python -m site` | Inspect Python's module search paths and site configuration |

### B.3. Package Management

| Command | Purpose |
|---|---|
| `python -m pip --version` | Display pip version and installation location |
| `python -m pip list` | List installed packages |
| `python -m pip list --outdated` | Identify packages with newer available versions |
| `python -m pip show package-name` | Display package metadata, location and dependencies |
| `python -m pip install package-name` | Install a package |
| `python -m pip install mkdocs-material` | Install MkDocs Material |
| `python -m pip install "package-name==2.5.0"` | Install an exact version |
| `python -m pip install --upgrade package-name` | Upgrade a package, subject to constraints |
| `python -m pip uninstall package-name` | Uninstall a package |
| `.venv/bin/python -m pip install package-name` | Install directly into the project environment |
| `python -m pip check` | Check for missing or incompatible declared dependencies |
| `python -m pip --help` | Display pip commands and options |
| `python -m pip install --help` | Display installation options |

!!! note "Executing pip"

    Running `python -m pip` invokes pip through the specified Python interpreter. This reduces the risk of installing packages into the wrong environment. It does not itself guarantee that the chosen interpreter is the intended one.

### B.4. Dependency Export and Restoration

| Command | Purpose |
|---|---|
| `python -m pip freeze` | Display installed packages in requirements format |
| `python -m pip freeze --all` | Include packages normally excluded from freeze output |
| `python -m pip freeze > requirements.txt` | Export installed packages, overwriting the destination file |
| `cat requirements.txt` | Inspect the requirements file |
| `python -m pip install -r requirements.txt` | Install dependencies specified in the file |
| `python -m pip check` | Verify declared dependency consistency |
| `git diff -- requirements.txt` | Review unstaged changes to a tracked requirements file |

`pip freeze` records installed packages rather than identifying only direct dependencies. Review its output before committing it, especially if the environment contains unrelated packages or local paths.

### B.5. Git Integration and Verification

| Command | Purpose |
|---|---|
| `cat .gitignore` | Inspect repository ignore rules |
| `grep -n 'venv' .gitignore` | Find relevant rules with line numbers |
| `git check-ignore -v .venv/` | Identify the applicable ignore rule |
| `git check-ignore -v --no-index .venv/` | Inspect ignore matching independently of the index |
| `git ls-files -- .venv/` | List tracked files inside the environment |
| `git status` | Inspect repository status |
| `git status --short` | Display compact status |
| `git status --short --ignored` | Include ignored paths in compact status |
| `git rm -r --cached .venv/` | Stage removal of previously tracked environment files while retaining local copies |
| `git add -- .gitignore requirements.txt` | Stage the ignore rules and dependency file, when present |
| `git diff --cached` | Review staged changes before committing |
| `git diff --cached --stat` | Summarise staged changes |

The `--` separator distinguishes options from path arguments. An empty result from `git ls-files -- .venv/` means no environment files are tracked. In short status output, `??` means untracked and `!!` means ignored.

### B.6. VS Code Commands

| Command or action | Purpose |
|---|---|
| `code .` | Open the current project in VS Code, if its CLI is available |
| `code --list-extensions` | List installed extensions |
| `code --install-extension ms-python.python` | Install the Microsoft Python extension |
| `Ctrl+Shift+P` | Open the Command Palette |
| `Python: Select Interpreter` | Select the project interpreter |
| `Python: Run Python File in Terminal` | Run the current Python file using the Python extension |
| `Terminal: Create New Terminal` | Open a new integrated terminal |

Interpreter selection and terminal activation should be verified separately.

This article accompanies the blog post [Virtual Environments Beyond the Activation Command](../../blog/posts/virtual-environments-beyond-the-activation-command.md)