## Comprehensive Command Reference
### Renaming the project

### B.1. Remote Repository Configuration and Accessibility

| Command | Description |
| --- | --- |
| `git remote -v` | Display configured remote names and their fetch and push URLs. |
| `git remote set-url origin git@github.com:lazaros-batsilas/engineering-notebook.git` | Update the URL associated with the remote named `origin`. |
| `ssh -T git@github.com` | Test SSH authentication with GitHub. |
| `git ls-remote origin` | Query references directly from the remote repository and verify repository accessibility. |

### B.2. Local Directory Management

| Command | Description |
| --- | --- |
| `pwd` | Display the current working directory. |
| `cd ~/Projects` | Navigate to the parent directory containing the project. |
| `ls -ld technical-mastery engineering-notebook` | Inspect the original and destination directory entries. |
| `mv -T technical-mastery engineering-notebook` | Rename the project directory without treating the destination as a containing directory (GNU mv). |
| `cd engineering-notebook` | Navigate to the renamed project directory. |
| `git rev-parse --show-toplevel` | Display the absolute path to the root of the current Git working tree. |

### B.3. Virtual Environment Diagnostics

| Command | Description |
| --- | --- |
| `python3 --version` | Display the version of the Python interpreter resolved by the `python3` command. |
| `ls -l requirements.txt` | Verify the existence of the requirements file and display its metadata. |
| `grep -nF 'technical-mastery' .venv/bin/activate` | Search the activation script for references to the previous project directory. |
| `head -n 1 .venv/bin/pip` | Display the first line of the pip executable script, which normally contains its interpreter shebang. |
| `command -v python` | Identify how the shell resolves the Python command. |
| `python -c "import sys; print(sys.executable)"` | Display the executable path of the currently invoked Python interpreter. |
| `python -m pip --version` | Display the pip version, installation path and associated Python version. |
| `python -m pip check` | Verify whether installed packages have missing or incompatible dependencies. |

### B.4. Virtual Environment Recreation

| Command | Description |
| --- | --- |
| `deactivate` | Deactivate the currently activated Python virtual environment. |
| `mv .venv .venv-bk` | Rename the existing virtual environment directory to preserve it temporarily as a backup. |
| `python3 -m venv .venv` | Create a new Python virtual environment. |
| `source .venv/bin/activate` | Activate the newly created virtual environment. |
| `python -m pip install -r requirements.txt` | Install the project's declared Python dependencies. |

### B.5. Visual Studio Code Configuration

| Command | Description |
| --- | --- |
| `code .` | Open the current project directory in Visual Studio Code. |
| `code --list-extensions` | List installed Visual Studio Code extensions. |
| `code --list-extensions \| grep -Fx 'ms-python.python'` | Verify whether the Microsoft Python extension is listed among the installed extensions. |
| `code --install-extension ms-python.python` | Install the Microsoft Python extension. |

The following commands are available through the VS Code Command Palette (`Ctrl + Shift + P`):

| Command | Description |
| --- | --- |
| `Python: Select Interpreter` | Select the Python interpreter associated with the current workspace. |
| `Developer: Reload Window` | Reload the current VS Code window and its workspace configuration. |

### B.6. Searching for Outdated Project References

| Command | Description |
| --- | --- |
| `git grep -in -e 'technical-mastery' -e 'technical mastery'` | Search tracked files for both forms of the previous project name, ignoring capitalization and displaying line numbers. |
| `git grep -il -e 'technical-mastery' -e 'technical mastery'` | List tracked files containing either form of the previous project name. |
| `grep -rniF -e 'technical-mastery' -e 'technical mastery' docs/` | Recursively search documentation files for both literal forms of the previous project name, including untracked files. |
| `git grep -inF 'the The Engineering Notebook'` | Identify potentially incorrect duplications of the definite article introduced during substitution. |
| `git grep -in -e 'technical-mastery' -e 'technical mastery' -- mkdocs.yml` | Search the MkDocs configuration for references to the previous project name. |

### B.7. Automated Text Modification

| Command | Description |
| --- | --- |
| `sed 's\|Technical Mastery\|The Engineering Notebook\|g' docs/blog/posts/*.md` | Preview the project name substitution across the selected blog posts. |
| `sed -i 's\|Technical Mastery\|The Engineering Notebook\|g' docs/blog/posts/*.md` | Apply the project name substitution to the selected blog posts in place. |

### B.8. Backup and Git Ignore Verification

| Command | Description |
| --- | --- |
| `git check-ignore -v .venv-bk/` | Identify the Git ignore rule, if any, that applies to the virtual environment backup directory. |
| `git ls-files -- .venv-bk/` | List any tracked files within the virtual environment backup directory. |

### B.9. Repository Change Verification

| Command | Description |
| --- | --- |
| `git status` | Display the current branch and the state of the working tree and staging area. |
| `git status --short` | Display the working tree and staging area status in a compact format. |
| `git diff` | Inspect unstaged changes to tracked files. |
| `git diff --stat` | Display a statistical summary of unstaged changes. |
| `git diff -- docs/` | Restrict the inspection of unstaged changes to the documentation directory. |
| `git diff -- mkdocs.yml` | Inspect unstaged changes to the MkDocs configuration file. |

### B.10. Website Verification

| Command | Description |
| --- | --- |
| `python -m mkdocs --version` | Display the MkDocs version using the currently invoked Python interpreter. |
| `python -m mkdocs build --strict` | Build the website and treat warnings as build failures. |
| `python -m mkdocs build --strict --verbose` | Build the website with strict validation and detailed diagnostic output. |
| `python -m mkdocs serve` | Start the MkDocs development server using the currently invoked Python interpreter. |

### B.11. Remote Synchronization Verification

| Command | Description |
| --- | --- |
| `git branch -vv` | Display local branches, commit information and upstream relationships. |
| `git fetch origin` | Refresh remote-tracking references without integrating changes into the local branch. |
| `git rev-list --left-right --count origin/main...main` | Count commits exclusive to the remote-tracking and local branches, respectively. |

### B.12. Relevant Command Options

| Command | Option | Description |
| --- | --- | --- |
| `git grep` | `-i` | Perform case-insensitive matching. |
| `git grep` | `-n` | Display matching line numbers. |
| `git grep` | `-e` | Explicitly specify a search pattern; can be repeated to provide multiple patterns. |
| `git grep` | `-l` | Display only filenames containing matches. |
| `grep` | `-r` | Search directories recursively. |
| `grep` / `git grep` | `-F` | Interpret search patterns as literal strings rather than regular expressions. |
| `grep` | `-x` | Require the pattern to match the entire line. |
| `sed` | `-i` | Modify files in place. |
| `sed` | `g` | Replace all matching occurrences on each line. |
| `mv` | `-T` | Treat the destination as a normal path rather than as a target directory (GNU mv). |
| `ls` | `-l` | Display detailed file or directory metadata. |
| `ls` | `-d` | Display directory entries rather than their contents. |
| `head` | `-n 1` | Display only the first line. |
| `python` | `-m` | Execute a module using the invoked Python interpreter. |
| `python` | `-c` | Execute the supplied Python code. |
| `mkdocs build` | `--strict` | Treat build warnings as failures. |
| `mkdocs build` | `--verbose` | Provide detailed diagnostic output. |

This article accompanies the blog post [Renaming the Project](../../blog/posts/renaming-the-project.md)