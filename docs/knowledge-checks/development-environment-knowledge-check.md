---
description: Assess your understanding of development environment configuration, Linux diagnostics, Git, SSH and Markdown.
---

# Development Environment – Knowledge Check

This knowledge check accompanies the blog post [Building a Development Environment I Can Trust](../blog/posts/building-my-development-environment.md).

## A. Conceptual Understanding

### A.1. Reproducibility

Why is it important to document the operating system, installed software versions and configuration choices of a development environment?

??? success "Answer"

    Documenting the development environment makes it easier to:

    - Recreate the environment on another machine.
    - Identify compatibility issues.
    - Diagnose unexpected behaviour.
    - Understand the configuration decisions made during development.

    Documentation alone does not guarantee reproducibility, but it provides an essential foundation for it.

### A.2. Git Configuration Levels

What is the difference between system, global and local Git configuration?

Which normally takes precedence when the same setting is defined at all three levels?

??? success "Answer"

    - System configuration applies across the system.
    - Global configuration applies to the current user.
    - Local configuration applies to a particular repository.

    Among these three levels, local configuration takes precedence over global configuration, which takes precedence over system configuration.

    Additional configuration mechanisms, such as command-line overrides, may take higher precedence.

### A.3. SSH Authentication

What are the respective roles of the public and private SSH keys when authenticating with GitHub?

Which key should be registered with GitHub?

??? success "Answer"

    The public key is registered with GitHub.

    The private key remains on the local machine and is used to prove possession of the corresponding key during authentication.

    The private key must never be uploaded, shared or committed to a repository.

### A.4. Markdown

Why is Markdown particularly suitable for maintaining technical documentation in a Git repository?

??? success "Answer"

    Markdown is a lightweight, plain-text markup language.

    Its advantages include:

    - Readability without specialized software.
    - Portability between different tools.
    - Compatibility with version control.
    - Straightforward comparison of changes.
    - Conversion into rendered documentation websites.

## B. Command Knowledge

### B.1. System Information

Which Linux commands would you use to obtain the following information?

1. Operating system identification.
2. Processor architecture, cores and threads.
3. RAM and swap usage.
4. Available disk space on mounted filesystems.

??? success "Answer"

    ```bash
    cat /etc/os-release
    lscpu
    free -h
    df -h
    ```

    The `-h` option displays memory or storage quantities in human-readable units.

### B.2. Software Verification

Provide the commands required to verify the installed versions of Python, pip, Git, Docker, the MySQL client and Visual Studio Code.

??? success "Answer"

    ```bash
    python3 --version
    pip --version
    git --version
    docker --version
    mysql --version
    code --version
    ```

    These commands verify the availability and versions of the corresponding executables.

### B.3. Repository Inspection

Which Git commands would you use to:

1. Identify the root directory of the current repository.
2. List local branches.
3. Display the working tree and staging area status.
4. Display a compact commit history.

??? success "Answer"

    ```bash
    git rev-parse --show-toplevel
    git branch
    git status
    git log --oneline
    ```

    Together, these commands provide information about the repository's location, branches, current state and history.

## C. Output Interpretation

### C.1. Processor Specifications

Consider the following abbreviated output from `lscpu`:

```text
CPU(s):                12
Thread(s) per core:     2
Core(s) per socket:     6
Socket(s):              1
```

How many physical cores and logical CPUs does the system have?

??? success "Answer"

    The system has:

    - 6 physical CPU cores.
    - 12 logical CPUs.

    The processor supports two hardware threads per physical core.

### C.2. Software Availability

Consider the following output:

```bash
docker --version
```

```text
Docker version 28.1.1
```

Does this establish that the Docker daemon is running and that the current user can execute containers?

??? success "Answer"

    No.

    The output establishes that the Docker CLI is available and reports its version.

    It does not establish that:

    - The Docker daemon is running.
    - The current user has permission to communicate with it.
    - Containers can be created or executed successfully.

### C.3. Git Configuration Sources

Consider the following abbreviated output from `git config --list --show-origin`:

```text
file:/home/user/.gitconfig  user.email=personal@example.com
file:.git/config           user.email=12345+user@users.noreply.github.com
```

Which email address will normally be used for new commits in the current repository?

??? success "Answer"

    ```text
    12345+user@users.noreply.github.com
    ```

    The repository-specific configuration takes precedence over the global configuration.

    This assumes that no higher-priority configuration or environment override is present.

## D. Practical Application

### D.1. Configuring Git Defaults

Configure Git so that:

- Newly initialized repositories use `main` as their default initial branch.
- Visual Studio Code is used as the default editor.
- Git waits until the editing operation is complete.

Verify the resulting configuration.

??? success "Answer"

    **Configuration**

    ```bash
    git config --global init.defaultBranch main
    git config --global core.editor "code --wait"
    ```

    **Verification**

    ```bash
    git config --get init.defaultBranch
    git config --get core.editor
    ```

    Expected output:

    ```text
    main
    code --wait
    ```

    Changing `init.defaultBranch` does not rename existing branches.

### D.2. Protecting Your Commit Identity

You want to use a GitHub-provided noreply email address for a public repository without changing the email configuration of your other projects.

Configure and verify the appropriate setting.

??? success "Answer"

    Run the following commands from within the intended repository:

    ```bash
    git config --local user.email "YOUR_GITHUB_NOREPLY_EMAIL"
    ```

    **Verification**

    ```bash
    git config --get user.email
    git config --list --show-origin
    ```

    The local configuration applies only to the current repository.

    Changing the configured email address does not modify existing commits.

### D.3. Cloning a Remote Repository

You have already created a GitHub repository containing a README and a Python-specific `.gitignore` file.

Clone the repository into `~/Projects` using SSH, enter the cloned directory and verify its remote configuration.

??? success "Answer"

    ```bash
    mkdir -p ~/Projects
    cd ~/Projects
    git clone git@github.com:YOUR_USERNAME/engineering-notebook.git
    cd engineering-notebook
    ```

    **Verification**

    ```bash
    git remote -v
    git status
    ls -a
    ```

    Verify that the configured remote points to the intended GitHub repository and that the expected files are present.

### D.4. Writing Technical Documentation

Write a Markdown fragment containing:

- A second-level heading.
- Bold text.
- An unordered list.
- A hyperlink.
- An inline command.
- A fenced Bash code block.

??? success "Answer"

    An example is:

    ````markdown
    ## Environment Verification

    **Required tools:**

    - Python
    - Git
    - Docker

    Consult the [Git documentation](https://git-scm.com/doc).

    Use `git --version` to verify the installed Git version.

    ```bash
    python3 --version
    git --version
    ```
    ````

    Other valid Markdown examples are equally acceptable.

## E. Troubleshooting

### E.1. Unrecognized Executable

Running the following command:

```bash
python3 --version
```

produces:

```text
python3: command not found
```

What are the possible causes, and how would you investigate the problem?

??? success "Answer"

    **Possible causes**

    - Python is not installed.
    - The executable has a different name.
    - The executable is located outside the directories listed in `PATH`.

    **Diagnosis**

    ```bash
    command -v python3
    echo "$PATH"
    ```

    If the command cannot be resolved, investigate whether Python is installed and where its executable is located.

    **Resolution**

    Install Python if necessary, use the correct executable name or correct the relevant `PATH` configuration.

    **Verification**

    ```bash
    python3 --version
    ```

### E.2. SSH Authentication Failure

Attempting to clone a repository using SSH produces:

```text
Permission denied (publickey).
```

How would you diagnose and resolve this problem?

??? success "Answer"

    **Diagnosis**

    ```bash
    ssh -T git@github.com
    ssh -vT git@github.com
    ```

    Possible causes include:

    - No suitable SSH key is available locally.
    - The corresponding public key has not been registered with GitHub.
    - SSH is attempting to authenticate using an incorrect key.

    **Resolution**

    Review the local SSH configuration and ensure that the correct public key is registered with the intended GitHub account.

    Never upload the private key.

    **Verification**

    ```bash
    ssh -T git@github.com
    ```

    A message confirming successful authentication while stating that GitHub does not provide shell access is expected.

### E.3. Git Does Not Wait for the Editor

Git launches Visual Studio Code when a commit message needs to be edited, but resumes execution before you have finished editing the message.

How would you investigate and resolve the problem?

??? success "Answer"

    **Diagnosis**

    ```bash
    git config --get core.editor
    git var GIT_EDITOR
    ```

    The second command identifies the editor Git will actually invoke, taking possible environment overrides into account.

    **Resolution**

    If the global editor configuration is responsible, correct it:

    ```bash
    git config --global core.editor "code --wait"
    ```

    The `--wait` option instructs Visual Studio Code to wait until the opened files are closed before returning control to Git.

    If a local configuration or environment variable overrides this setting, correct that override instead.

    **Verification**

    ```bash
    git var GIT_EDITOR
    ```

    Confirm that the effective editor is configured correctly and test it during an appropriate Git editing operation.
