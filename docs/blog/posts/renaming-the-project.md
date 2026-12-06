---
date: 2026-11-30
categories:
  - Learning Journey
  - Development Environment
---

# Renaming the Project

The initial name of the project was "Technical Mastery". I found this name rather vague and abstract, as it did not adequately describe the purpose or nature of the website. Therefore, I decided to rename it to "The Engineering Notebook".

At first, I felt a little apprehensive about the process, as it seemed like a drastic change. However, it turned out to be fairly straightforward.

<!-- more -->

## Basic Steps

The migration involved the following steps:

### 1. Renaming the Repository on GitHub

The repository can be renamed directly through its settings on GitHub. It is important to navigate to the settings of the repository itself rather than the personal account settings.

### 2. Updating the Local Git Remote Configuration

It is not necessary to clone the project again from GitHub. Instead, it is sufficient to update the local Git configuration so that it points to the renamed repository.

This is done by updating the URL associated with `origin`. As discussed [here](understanding-git-remotes.md), `origin` is not a branch but a locally configured name for a remote repository.

```bash
git remote set-url origin git@github.com:lazaros-batsilas/engineering-notebook.git
git remote -v
```

The output should contain the updated remote URL:

```text
origin  git@github.com:lazaros-batsilas/engineering-notebook.git (fetch)
origin  git@github.com:lazaros-batsilas/engineering-notebook.git (push)
```

### 3. Renaming the Local Project Directory

After deactivating the virtual environment and closing VS Code, I renamed the local project directory.


### 4. Recreating the Virtual Environment

Python virtual environments may contain absolute filesystem paths. Renaming the project directory can therefore cause the existing environment to stop functioning correctly.

After backing up the `.venv` directory, I created a new virtual environment and reinstalled all dependencies using the existing `requirements.txt` file.

```bash
mv .venv .venv-bk
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

The backup can be removed once the new environment has been successfully verified.

### 5. Configuring the Python Interpreter in VS Code

To configure the Python interpreter, open the Command Palette (`Ctrl + Shift + P`), select `Python: Select Interpreter` and choose the newly created virtual environment.

In my case, it was necessary to enable the Python extension, even though I had already done so before renaming the project. I also had to reload the VS Code window using `Developer: Reload Window`.

### 6. Updating References to the Previous Project Name

A command I found particularly useful was `git grep`. It works similarly to `grep` but, by default, searches only files tracked by Git.

I initially performed a case-insensitive search for references to the previous project name, including both its hyphenated and non-hyphenated forms.

```bash
git grep -in -e 'technical-mastery' -e 'technical mastery'
```

I then used `sed` to replace references in selected files. I had to done this multiple times because of the different versions of the string (uppercase, hyphenated and so on) and different file folders in the code base. An example is below.

```bash
sed -i 's|Technical Mastery|The Engineering Notebook|g' docs/blog/posts/*.md
```

Some changes had to be made manually to account for the surrounding text. For example, an existing definite article could result in the awkward duplication "the The Engineering Notebook".

### 7. Building and Verifying the Website

The final step was to review the changes, build the website and verify that its content, navigation and functionality remained intact.

```bash
git diff
python -m mkdocs build --strict
```

## What I learned

- Changing the name of the project seemed at first daunting but it turned out to be not so difficult.
- Perhaps the trickiest part is updating the occurances of the inital name in all files of the project.
- A good approach is to count all matches with possible variations of the target string using grep, and then divide up more specific matches for making chnages using sed

The project now continues under its new identity: **The Engineering Notebook**.