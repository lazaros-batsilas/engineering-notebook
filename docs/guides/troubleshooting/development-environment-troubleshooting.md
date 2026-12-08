## Troubleshooting and Diagnostics
### Setting up my Development Environment

### A.1. Development Tool Is Not Recognized

When executing a version verification command, the shell may return an error such as:

```text
command not found
```

Possible causes include:

- The software is not installed.
- The executable is not included in the directories listed in `PATH`.
- An incorrect executable name has been used.

For example, to investigate Python availability:

```bash
command -v python3
python3 --version
echo "$PATH"
```

The `command -v` command identifies how the shell resolves a command, while `PATH` determines which directories are searched for executable files.

`command -v` is similar to `which` but provides a more comprehensive way of determining how the shell resolves a command. Unlike most implementations of which, it can also recognize shell builtins, functions and aliases.

If the software is missing, install it using the appropriate installation procedure. If it is already installed, verify its executable name and location.

### A.2. Incorrect Git Configuration

Git may use an unexpected email address, editor or default initial branch name.

Inspect the existing configuration and its sources:

```bash
git config --list --show-origin
```

This lists all config parameters. With the flag --show-origin the source of the definition of these values is shown. 

Values can be examined separately:

```bash
git config --get user.email
git config --get core.editor
git config --get init.defaultBranch
```

Git configuration can exist at multiple levels, including system, global and repository-specific levels. A repository-specific setting normally takes precedence over the corresponding global setting.

To configure a repository-specific email address:

```bash
git config --local user.email "YOUR_GITHUB_NOREPLY_EMAIL"
```

To restore the intended global editor and default initial branch:

```bash
git config --global core.editor "code --wait"
git config --global init.defaultBranch main
```

Run the verification commands again to confirm the effective configuration.

!!! note
    Changing the configured email address does not modify existing commits. Similarly, changing `init.defaultBranch` does not rename existing branches.

### A.3. SSH Authentication with GitHub Fails

When testing SSH authentication or cloning a repository, GitHub may return:

```text
Permission denied (publickey).
```

First, test the SSH connection:

```bash
ssh -T git@github.com
```

If authentication fails, obtain more detailed diagnostic information:

```bash
ssh -vT git@github.com
```

Possible causes include:

- No suitable SSH key is available locally.
- The corresponding public key has not been registered with GitHub.
- SSH is attempting to authenticate using an incorrect key.

Review the SSH configuration and verify that the correct public key is registered with the intended GitHub account.

After resolving the problem, repeat the authentication test.

!!! note
    GitHub does not provide interactive shell access. A message confirming successful authentication but stating that shell access is unavailable is expected.

!!! warning
    Never upload or share a private SSH key. Only the corresponding public key should be registered with GitHub.


### A.4. The Repository Points to an Incorrect Remote

A repository may have been cloned from an unintended remote, or its configured remote URL may no longer be valid. For example the repository might have been renamed.

Inspect the configured remote URLs:

```bash
git remote -v
```

The reponse should be something like this:

```bash
origin	git@github.com:lazaros-batsilas/engineering-notebook.git (fetch)
origin	git@github.com:lazaros-batsilas/engineering-notebook.git (push)
```

If the URL associated with `origin` is incorrect, update it:

```bash
git remote set-url origin git@github.com:YOUR_USERNE/YOUR_REPOSITORY.git
```

To verify that the remote repository is accessible:

```bash
git ls-remote origin
```

Note that `git remote -v` displays locally stored configuration, whereas `git ls-remote origin` communicates with the remote repository.

### A.5. Git Does Not Wait for Visual Studio Code

Certain Git operations require the user to provide or edit text, such as entering a commit message or modifying the sequence of commits during an interactive rebase. For these operations, Git invokes a configured text editor.

To inspect the configured editor, run:

```bash
git config --get core.editor
```

The intended configuration is:

```text
code --wait
```

This configuration instructs Git to use Visual Studio Code as its text editor.

To determine which editor Git will actually invoke, taking into account possible environment variable overrides, run:

```bash
git var GIT_EDITOR
```

If necessary, update the global configuration:

```bash
git config --global core.editor "code --wait"
```

The `--wait` option instructs Visual Studio Code to wait until the opened files are closed before returning control to Git. Without this option, Git may resume execution before the user has finished editing the file.

This article accompanies the blog post [Building my Development Environment](../../blog/posts/building-my-development-environment.md)