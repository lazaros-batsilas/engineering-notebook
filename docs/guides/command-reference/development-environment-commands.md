## Comprehensive Command Reference
### Development Environment

### B.1. System Information

| Command | Description |
| --- | --- |
| `cat /etc/os-release` | Display operating system identification and version information. |
| `lscpu` | Display CPU architecture, processor specifications, cores and threads. |
| `free -h` | Display memory and swap usage in human-readable units. |
| `df -h` | Display disk space usage and available capacity for mounted filesystems in human-readable units. |

### B.2. Software Verification and Executable Diagnostics

| Command | Description |
| --- | --- |
| `python3 --version` | Display the Python interpreter version. |
| `pip --version` | Display the pip version, installation path and associated Python version. |
| `git --version` | Display the installed Git version. |
| `docker --version` | Display the Docker CLI version. |
| `mysql --version` | Display the MySQL client version. |
| `code --version` | Display the Visual Studio Code version and build information. |
| `vim --version` | Display the Vim version, build information and supported features. |
| `command -v python3` | Identify how the shell resolves the `python3` command. |
| `echo "$PATH"` | Display the directories searched by the shell when locating executable files. |

### B.3. Git Configuration

| Command | Description |
| --- | --- |
| `git config --global init.defaultBranch main` | Set `main` as the default initial branch for newly initialized repositories. |
| `git config --global core.editor "code --wait"` | Configure Visual Studio Code as the default Git editor and instruct Git to wait until the editing operation is complete. |
| `git config --local user.email "YOUR_GITHUB_NOREPLY_EMAIL"` | Configure the commit email address for the current repository only. |
| `git config --list --show-origin` | Display Git configuration entries and their sources. |
| `git config --get user.email` | Display the effective configured Git commit email address. |
| `git config --get core.editor` | Display the effective Git editor configuration. |
| `git config --get init.defaultBranch` | Display the configured default initial branch name. |

### B.4. SSH Authentication and Diagnostics

| Command | Description |
| --- | --- |
| `ssh -T git@github.com` | Test SSH authentication with GitHub without requesting a pseudo-terminal. |
| `ssh -vT git@github.com` | Test SSH authentication with verbose diagnostic output. |

### B.5. Directory Management and Repository Creation

| Command | Description |
| --- | --- |
| `pwd` | Display the current working directory. |
| `ls -a` | List directory contents, including hidden files and directories. |
| `mkdir -p ~/Projects` | Create the Projects directory if it does not already exist. |
| `cd ~/Projects` | Change the current working directory to the Projects directory. |
| `git clone git@github.com:YOUR_USERNAME/engineering-notebook.git` | Clone the remote repository locally using SSH. |
| `cd engineering-notebook` | Change the current working directory to the cloned repository. |
| `cd ~/Projects/engineering-notebook` | Navigate directly to the repository using a path relative to the user's home directory. |

### B.6. Repository Verification

| Command | Description |
| --- | --- |
| `git status` | Display the current branch and the state of the working tree and staging area. |
| `git branch` | List local branches and identify the currently checked-out branch. |
| `git log --oneline` | Display commit history in a compact, single-line-per-commit format. |
| `git rev-parse --show-toplevel` | Display the absolute path to the root of the current Git working tree. |

### B.7. Remote Configuration and Verification

| Command | Description |
| --- | --- |
| `git remote -v` | Display configured remote names and their fetch and push URLs. |
| `git remote set-url origin <url>` | Update the URL associated with the remote named `origin`. |
| `git ls-remote origin` | Query references directly from the remote repository and verify remote accessibility. |

This article accompanies the blog post [Building my Development Environment](../../blog/posts/building-my-development-environment.md)

