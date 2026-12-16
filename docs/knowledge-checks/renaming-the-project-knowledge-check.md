---
description: Assess your understanding of project renaming, repository migration, filesystem dependencies and post-migration verification.
---

# Renaming the Project – Knowledge Check

This knowledge check accompanies the blog post [Renaming the Project](../blog/posts/renaming-the-project.md).

## A. Conceptual Understanding

### A.1. Identity boundaries

A repository is renamed on GitHub and the local directory is renamed, but the website title stays unchanged. Explain which components are independent.

??? success "Answer"

    The GitHub repository name, the local directory name and the website title are independently configured components.

    - **GitHub repository name:** Identifies the repository on GitHub and forms part of its remote URL.
    - **Local directory name:** Identifies the directory containing the local repository. Renaming it does not change the Git history or remote configuration.
    - **Remote URL:** Defines the location of the remote repository and is stored in the local Git configuration.
    - **Website title:** Is defined independently by the `site_name` property in `mkdocs.yml`.
    - **Website URL:** Depends on the hosting and deployment configuration. For GitHub Pages, renaming the repository may also affect the website URL.

    Renaming the GitHub repository or the local directory does not automatically update the website title. To change the title, modify `site_name` in `mkdocs.yml` and redeploy the website.

    After renaming the repository, verify the remote URL using `git remote -v` and update it if necessary. Also verify the `site_url` property in `mkdocs.yml` and the deployment configuration.

    The key principle is that repository identity, local filesystem organization, remote connectivity and website presentation belong to separate configuration layers.

## B. Command Knowledge

### B.1. Remote migration

Update the fetch URL for origin and verify whether an explicitly configured push URL still points to the old repository.

??? success "Answer"

    1. Inspect the current fetch and push URLs:

        `git remote -v`

    2. Update the fetch URL for `origin`:

        `git remote set-url origin <NEW-URL>`

    3. Check whether a separate push URL has been explicitly configured:

        `git config --get-all remote.origin.pushurl`

        If no output is returned, Git uses the fetch URL as the push URL by default.

    4. Verify the effective fetch and push URLs:

        `git remote get-url origin`

        `git remote get-url --push origin`

    5. If the explicitly configured push URL still points to the old repository, update it:

        `git remote set-url --push origin <NEW-URL>`

    6. Verify the final configuration:

        `git remote -v`

    7. Test connectivity without modifying the remote repository:

        `git ls-remote origin`

    Updating the fetch URL does not automatically update an explicitly configured push URL. However, if no separate push URL has been configured, the push operation uses the updated fetch URL.

## C. Output Interpretation

### C.1. Broken interpreter path

After renaming the parent directory, a console script reports bad interpreter: no such file or directory, but `.venv/bin/python` works. Explain.

??? success "Answer"

    Python virtual environments are not generally portable because installed console scripts typically contain absolute paths to the virtual environment's Python interpreter in their shebang lines.

    For example, before renaming the parent directory, the shebang of `.venv/bin/mkdocs` might be:

        #!/home/user/Projects/old-name/.venv/bin/python

    The recommended solution is to recreate the virtual environment in the renamed directory and reinstall its dependencies:

        deactivate
        rm -rf .venv
        python3 -m venv .venv
        source .venv/bin/activate
        python -m pip install -r requirements.txt

    Run `deactivate` only if the environment is currently activated, and ensure that the dependencies are recorded before deleting it.

    Manually correcting individual shebang lines is not recommended because other scripts and activation files may also contain outdated absolute paths.

    The fact that the Python interpreter works does not establish that the entire virtual environment remains functional.

## D. Practical Application

### D.1. Migration plan

Design a rename workflow that preserves unpublished commits, uncommitted changes and dependency reproducibility.

??? success "Answer"

    1. Review current state

        - Inspect the repository status and current branch:

            `git status`

            `git branch -vv`

        - Fetch the latest remote references and identify unpublished commits:

            `git fetch origin`

            `git log origin/main..main --oneline`

    2. Backup the current commit history:

        - Create a backup branch

            `git branch backup-before-rename`

        -   Preserve uncommitted changes, including untracked files:

            `git stash push -u -m "Before repository rename"`

        -   Verify the stash using `git stash list`. Preserve important ignored files separately, since `-u` does not include them.

    3. Record the installed Python dependencies before removing or recreating the virtual environment:

        `python -m pip freeze > requirements-backup.txt`

        Preserve the existing dependency specification and record the Python version using `python --version`.

    4. Create new virtual environment

        - Deactivate the virtual environment and rename the repository on GitHub.

        - Navigate to the parent directory and rename the local repository directory:

            `mv old-name new-name`

            `cd new-name`

        - Recreate the virtual environment using the appropriate Python version and reinstall the dependencies from the recorded dependency specification.

    5. Update the remote URL and verify both fetch and push URLs:

        `git remote set-url origin <NEW-URL>`

        `git remote -v`

        If a separate push URL has been configured, update it as necessary.

 

    6. Restore the uncommitted changes using:

        `git stash apply --index`

        Verify that the changes and their staging state have been restored before removing the stash with `git stash drop`.

    7. Update repository-dependent settings in `mkdocs.yml`, including `repo_url`, `repo_name` and `site_url`, where applicable.

    8.  Verify changes
        - Repository integrity, commit history and remote connectivity

            `git status`

            `git log --oneline --graph --all`

            `git ls-remote origin`

        - Verify the reconstructed Python environment and website:

            `python -m pip check`

            `mkdocs build --strict`

            `mkdocs serve`

        - Review all changes before committing configuration updates or pushing unpublished commits.

    Renaming a repository or its local directory does not inherently modify Git history, the index or the working tree contents. The main risks concern remote URLs, absolute filesystem paths, virtual environment portability and deployment configuration.

    A backup branch and stash provide local recovery mechanisms but do not constitute an independent backup. For additional protection, preserve a separate copy of the repository, including its `.git` directory, before performing the migration.

### D.2. Text migration

Replace an old project name without introducing duplicate articles or changing unrelated identifiers.

??? success "Answer"

    1. Inspect the repository status using `git status` and preserve any uncommitted changes.
    2. Identify occurrences of the old project name using:

        `git grep -n -F 'Old Project Name'`

    3. Classify the occurrences according to their purpose:
        - Website titles and project descriptions
        - Repository names and URLs
        - File and directory names
        - Historical references
        - Unrelated identifiers containing similar text
    4. Determine which occurrences require replacement and which should remain unchanged.
    5. Update the existing articles rather than creating duplicate documents.
    6. If filenames must change, use `git mv` and update all affected relative links and navigation entries in `mkdocs.yml`.
    7. Perform targeted replacements rather than an unrestricted global substitution.
    8. Search again for the old project name and verify that any remaining occurrences are intentional.
    9. Review the changes using `git diff` and `git diff --cached`, checking for unintended replacements, duplicate content and accidental deletions.
    10. Run `mkdocs build --strict` and `mkdocs serve` to verify structural validity and the website's appearance.
    11. Stage and commit the changes as a single logical operation.

    The objective is to update the project's identity while preserving its existing content, historical accuracy, navigation structure and unrelated technical identifiers.

## E. Troubleshooting

### E.1. Redirect masks stale configuration

Fetch succeeds after a repository rename despite origin still containing the old URL. Explain why this is not sufficient verification.

??? success "Answer"

    GitHub typically redirects requests from the old repository URL to the new one after a repository rename. Consequently, `git fetch origin` may succeed even though `origin` still points to the old URL.

    However, a successful fetch only confirms that the remote repository is currently accessible. It does not establish that the local remote configuration is correct.

    Relying on the redirect introduces an unnecessary dependency, particularly because the redirect may stop working if a new repository is created under the old name.

    To verify and correct the configuration:

    1. Inspect the configured fetch and push URLs:

        `git remote -v`

    2. Update the fetch URL:

        `git remote set-url origin <NEW-URL>`

    3. Check whether a separate push URL has been explicitly configured:

        `git config --get-all remote.origin.pushurl`

    4. Update the push URL if necessary:

        `git remote set-url --push origin <NEW-URL>`

    5. Verify the final configuration:

        `git remote -v`

    6. Verify remote read connectivity without modifying the remote repository:

        `git ls-remote origin`

    Successful connectivity does not necessarily imply correct configuration. Both the configured remote URLs and their functionality must be verified independently.
