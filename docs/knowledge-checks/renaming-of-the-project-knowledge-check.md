---
description: Assess your understanding of project renaming, repository migration, filesystem dependencies and post-migration verification.
---

# Renaming the Project – Knowledge Check

This knowledge check accompanies the blog post [Renaming the Project](../blog/posts/renaming-the-project.md).

## A. Conceptual Understanding

### A.1. Independent Project Components

Explain the relationship between the following components of a development project:

- Repository name on GitHub.
- Local project directory name.
- Git remote URL.
- Website name defined in `mkdocs.yml`.

Does changing one of these automatically update the others?

Is it necessary to clone a repository again after renaming it on GitHub?

??? success "Answer"

    These components represent distinct aspects of the project's identity.

    | Component | Responsibility |
    | --- | --- |
    | GitHub repository name | Identifies the repository on GitHub |
    | Local directory name | Determines the project's location on the local filesystem |
    | Git remote URL | Determines where Git communicates with the remote repository |
    | Website name | Determines the displayed identity of the documentation website |

    Changing one component does not generally update the others automatically.

    Renaming a repository on GitHub does not require cloning it again.

    Updating the local remote URL is sufficient to redirect Git operations to the renamed repository.

    The existing local commit history, branches and working tree remain intact.

### A.2. Virtual Environment Portability

Why might a Python virtual environment stop functioning after its parent project directory has been renamed?

Why is recreating the environment generally preferable to manually correcting its internal files?

??? success "Answer"

    Python virtual environments may contain absolute filesystem paths.

    These can appear in:

    - Activation scripts.
    - Interpreter shebangs in installed executable scripts.
    - Other generated configuration files.

    Renaming the parent directory may invalidate these paths.

    Manually correcting individual files may resolve some problems while leaving others undetected.

    Recreating the virtual environment and reinstalling its dependencies from `requirements.txt` is generally a more reliable approach.

    The original environment should be retained temporarily as a backup until the replacement has been verified.

## B. Command Knowledge

### B.1. Updating the Remote Repository URL

A GitHub repository has been renamed from `technical-mastery` to `engineering-notebook`.

Provide commands to:

1. Update the URL associated with `origin`.
2. Verify the updated configuration.
3. Verify that the renamed repository is accessible.

Assume that SSH authentication is already configured.

??? success "Answer"

    ```bash
    git remote set-url origin git@github.com:YOUR_USERNAME/engineering-notebook.git
    git remote -v
    git ls-remote origin
    ```

    The first command updates the local remote configuration.

    The second displays the configured fetch and push URLs.

    The third communicates directly with the remote repository.

    GitHub generally redirects requests from the previous repository URL, but relying on this redirection is not recommended as a permanent solution.

    If a separate push URL has been configured explicitly, inspect and update it independently if necessary.

### B.2. Searching for Previous Project Names

Provide a single Git command that searches tracked files for both of the following strings:

- `technical-mastery`
- `technical mastery`

The search should ignore capitalization and display line numbers.

Then explain how to restrict the search to `mkdocs.yml`.

??? success "Answer"

    ```bash
    git grep -inF -e 'technical-mastery' -e 'technical mastery'
    ```

    | Option | Purpose |
    | --- | --- |
    | `-i` | Ignore capitalization |
    | `-n` | Display matching line numbers |
    | `-F` | Interpret patterns as literal strings |
    | `-e` | Explicitly specify a search pattern |

    Multiple patterns can be supplied using repeated `-e` options.

    A line matching either pattern is selected.

    To restrict the search to the website configuration:

    ```bash
    git grep -inF -e 'technical-mastery' -e 'technical mastery' -- mkdocs.yml
    ```

    By default, git grep searches tracked files in the working tree.

## C. Output Interpretation

### C.1. Outdated Absolute Paths

After renaming the local project directory, the following commands are executed:

```bash
pwd
head -n 1 .venv/bin/pip
```

The output is:

```text
/home/user/Projects/engineering-notebook
#!/home/user/Projects/technical-mastery/.venv/bin/python
```

What does the discrepancy indicate?

Does the existence of `.venv/bin/pip` establish that pip is still functional?

??? success "Answer"

    The current project directory reflects the new project name.

    However, the shebang in the pip executable script still references the interpreter under the previous project directory.

    When the pip script is executed directly, the operating system attempts to use the interpreter specified in that shebang.

    If the original interpreter path no longer exists, execution may fail.

    The existence of the pip script therefore does not establish that it remains functional.

    The output provides evidence that the virtual environment contains outdated absolute paths and should generally be recreated.

## D. Practical Application

### D.1. Renaming the Local Project Directory

The project is currently located at:

```text
~/Projects/technical-mastery
```

Rename it to:

```text
~/Projects/engineering-notebook
```

Describe the necessary precautions and verify that the Git repository remains accessible after the operation.

??? success "Answer"

    Deactivate the virtual environment if it is active:

    ```bash
    deactivate
    ```

    Close the VS Code workspace and any processes that depend on the existing project location.

    Navigate to the parent directory:

    ```bash
    cd ~/Projects
    ```

    Inspect the original and destination paths:

    ```bash
    ls -ld technical-mastery engineering-notebook
    ```

    Confirm that the original directory exists and that the destination does not already exist.

    Rename the directory:

    ```bash
    mv -T technical-mastery engineering-notebook
    ```

    The GNU mv option `-T` treats the destination as a normal path rather than as a directory into which the source should be moved.

    Enter the renamed directory:

    ```bash
    cd engineering-notebook
    ```

    Verify the repository:

    ```bash
    pwd
    git rev-parse --show-toplevel
    git status
    git log --oneline -5
    ```

    For a conventional standalone Git repository, the `.git` directory moves together with the project.

    The repository's commit history and branches remain intact.

    Recreate the virtual environment and reopen the project in VS Code before resuming development.

### D.2. Complete Migration Verification

The GitHub repository and local directory have been renamed successfully.

What additional steps are required before the entire project migration can be considered complete?

??? success "Answer"

    **1. Remote configuration and accessibility**

    ```bash
    git remote -v
    git ls-remote origin
    ```

    Verify that Git communicates with the renamed repository.

    **2. Virtual environment recreation**

    Ensure that the existing environment is inactive and that the backup destination does not already exist.

    ```bash
    mv .venv .venv-bk
    python3 -m venv .venv
    source .venv/bin/activate
    python -m pip install -r requirements.txt
    python -m pip check
    ```

    Retain the backup until the replacement environment has been verified.

    **3. Editor configuration**

    Reopen the renamed project in VS Code and select the newly created Python interpreter.

    Verify that the required extensions are enabled.

    **4. Documentation and website configuration**

    ```bash
    git grep -inF -e 'technical-mastery' -e 'technical mastery'
    ```

    Review the remaining references and update them where appropriate.

    Inspect the website name, repository URL and related configuration in `mkdocs.yml`.

    Historical references to the original project name may be intentionally retained.

    **5. Repository verification**

    ```bash
    git status --short
    git diff
    ```

    Review the changes and ensure that temporary backup directories are not accidentally staged.

    **6. Functional verification**

    ```bash
    python -m mkdocs build --strict
    python -m mkdocs serve
    ```

    Inspect the rendered website and verify its content, links and navigation.

    **7. Synchronization**

    After committing and publishing the intended migration changes:

    ```bash
    git fetch origin
    git rev-list --left-right --count origin/main...main
    git status
    ```

    The expected divergence count is `0 0`, assuming no subsequent remote changes.

    A successful migration requires consistency across the repository, filesystem, development environment and documentation website.

## E. Troubleshooting

### E.1. Python Commands Are Missing from VS Code

After reopening the renamed project, the `Python: Select Interpreter` command is no longer available in the VS Code Command Palette.

How would you investigate and resolve the problem?

??? success "Answer"

    **Possible causes**

    - The Microsoft Python extension is not installed.
    - The extension is installed but disabled for the current workspace.
    - The VS Code window needs to be reloaded.

    **Diagnosis**

    ```bash
    code --list-extensions | grep -Fx 'ms-python.python'
    ```

    The grep options perform a fixed-string search requiring an exact match of the entire line.

    If the extension is listed, verify that it is enabled in the current workspace.

    **Resolution**

    If the extension is missing, install it:

    ```bash
    code --install-extension ms-python.python
    ```

    If it is disabled, enable it for the workspace.

    Reload the VS Code window using:

    ```text
    Developer: Reload Window
    ```

    Select the newly created interpreter using:

    ```text
    Python: Select Interpreter
    ```

    **Verification**

    Open a new integrated terminal and execute:

    ```bash
    python -c "import sys; print(sys.executable)"
    ```

    Confirm that the interpreter path corresponds to the renamed project directory.

    Also run a Python verification script using the VS Code Python extension to confirm that its selected interpreter is correct.

    An installed extension is not necessarily enabled or active in every workspace.

### E.2. Automated Substitutions Introduce Incorrect Text

After replacing `Technical Mastery` with `The Engineering Notebook`, the following sentence appears in a blog post:

```text
Welcome to the The Engineering Notebook website.
```

Why did this happen?

How would you identify similar problems throughout the repository?

??? success "Answer"

    The automated substitution replaced the project name without considering the surrounding grammatical context.

    The original sentence already contained the definite article `the`.

    Since the replacement also begins with `The`, the resulting sentence contains a duplicated article.

    Search for similar occurrences in tracked files:

    ```bash
    git grep -inF 'the The Engineering Notebook'
    ```

    Review the surrounding text and correct the affected sentences individually.

    For example:

    ```text
    Welcome to The Engineering Notebook website.
    ```

    Review the remaining migration changes:

    ```bash
    git diff -- docs/
    git diff -- mkdocs.yml
    ```

    Finally, validate the website:

    ```bash
    python -m mkdocs build --strict
    ```

    A technically correct substitution does not necessarily produce grammatically or semantically correct content.

    Automated text modifications should always be followed by a contextual review.
