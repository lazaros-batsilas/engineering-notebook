# Development Environment — Knowledge Check

This knowledge check assesses the fundamental concepts involved in establishing a reliable, reproducible and secure software development environment.

Attempt to answer each question before revealing the suggested answer.

## 1. System and Software Verification

### Question 1 — System information

Which Linux commands would you use to determine the following?

- Operating system and distribution version
- Processor architecture and specifications
- Available RAM and swap space
- Available filesystem storage

??? success "Reveal answer"

    - `cat /etc/os-release`
    - `lscpu`
    - `free -h`
    - `df -h`

### Question 2 — Software availability

How would you verify that Python, Git, Docker, MySQL and VS Code are installed and determine their versions?

??? success "Reveal answer"

    ```bash
    python3 --version
    git --version
    docker --version
    mysql --version
    code --version
    ```

### Question 3 — Installation versus functionality

The command `docker --version` executes successfully.

Does this establish that Docker containers can be created and executed successfully on the system?

??? success "Reveal answer"

    No. It confirms that the Docker CLI is available and reports its version.

    It does not establish that the Docker daemon is running or that the current user has sufficient permissions to communicate with it.

    Further verification is necessary.

## 2. Git Configuration

### Question 4 — Configuration scopes

What is the difference between the `--global` and `--local` options when configuring Git?

??? success "Reveal answer"

    - `--global` modifies the configuration associated with the current operating system user.
    - `--local` modifies the configuration of the current Git repository.

    Repository-specific configuration generally takes precedence over global configuration when both define the same setting.

### Question 5 — Repository-specific identity

You want to use your personal email address for private repositories but a GitHub-provided noreply email address for a particular public repository.

How would you accomplish this without affecting other repositories?

??? success "Reveal answer"

    From within the public repository, run:

    ```bash
    git config --local user.email "YOUR_GITHUB_NOREPLY_EMAIL"
    ```

    This overrides the global email configuration for the current repository.

### Question 6 — Configuration verification

How would you determine the effective Git username and email address for the current repository? How would you identify the configuration files from which these values originate?

??? success "Reveal answer"

    To inspect the effective values:

    ```bash
    git config user.name
    git config user.email
    ```

    To identify their origins:

    ```bash
    git config --show-origin --get user.name
    git config --show-origin --get user.email
    ```

### Question 7 — Default branch name

What does the following command accomplish?

```bash
git config --global init.defaultBranch main
```

Does it rename branches in existing repositories?

??? success "Reveal answer"

    It configures `main` as the default initial branch name for newly initialised repositories.

    It does not rename existing branches or determine the default branch of a repository created on GitHub.

### Question 8 — Default editor

What is the purpose of the following command, and why is the `--wait` option necessary?

```bash
git config --global core.editor "code --wait"
```

??? success "Reveal answer"

    It configures VS Code as the default editor for Git operations requiring text editing, such as editing commit messages.

    The `--wait` option ensures that the VS Code command waits until the relevant file is closed before returning control to Git.

    Without it, Git may continue before the user has finished editing.

## 3. SSH Authentication

### Question 9 — Authentication methods

What is the fundamental difference between cloning a GitHub repository using HTTPS and cloning it using SSH?

??? success "Reveal answer"

    HTTPS uses the HTTP protocol over TLS. Authenticated Git operations may use access tokens or credentials managed by a credential helper.

    SSH uses the Secure Shell protocol and commonly authenticates the user through a public-private key pair.

    Both methods can provide secure communication with GitHub.

### Question 10 — Public and private keys

Which SSH key should be uploaded to GitHub? Why should the other key never be shared?

??? success "Reveal answer"

    The public key should be uploaded to GitHub.

    The private key must remain under the user's control because possession of it may allow another party to authenticate as that user, subject to any additional protections.

### Question 11 — Authentication verification

What does the following command verify?

```bash
ssh -T git@github.com
```

Does successful authentication guarantee that you can push to every repository on GitHub?

??? success "Reveal answer"

    It tests SSH authentication with GitHub.

    Successful authentication establishes that GitHub recognises the SSH credentials being used.

    It does not establish that the authenticated account has write permission for every repository. Authentication and authorisation are distinct concepts.

## 4. Repository Creation and Verification

### Question 12 — Remote-first repository creation

A repository has already been created on GitHub and initialised with a `README.md` and a `.gitignore` file.

Should you initialise a new local repository using `git init` or clone the existing repository using `git clone`? Explain your reasoning.

??? success "Reveal answer"

    Clone the existing repository:

    ```bash
    git clone git@github.com:USERNAME/REPOSITORY.git
    ```

    Cloning retrieves the existing repository history and establishes the local repository and its remote configuration.

    Independently initialising a local repository could create a separate history that would subsequently need to be reconciled with the remote repository.

### Question 13 — Repository diagnostics

What information does each of the following commands provide?

```bash
git status
git remote -v
git branch
git log --oneline
```

??? success "Reveal answer"

    - `git status`: Displays the working tree and staging area status, along with branch information.
    - `git remote -v`: Displays configured remote names and their fetch and push URLs.
    - `git branch`: Lists local branches and identifies the currently checked-out branch, if any.
    - `git log --oneline`: Displays a compact representation of the commit history reachable from the current `HEAD`.

## 5. Security and Privacy

### Question 14 — Commit identity and privacy

You discover that your global Git configuration contains your personal email address.

You change the repository-specific email address to a GitHub-provided noreply address.

Does this also remove your personal email address from previously created commits?

??? success "Reveal answer"

    No. Changing the Git configuration affects the identity used when creating subsequent commits.

    Existing commits retain their original author and committer metadata.

    Changing that metadata requires rewriting the affected commit history.

### Question 15 — Accidental publication of sensitive information

You accidentally commit and push a file containing an API key to a public GitHub repository.

You subsequently delete the file and push another commit.

Is the security issue resolved?

??? success "Reveal answer"

    No. The API key may remain accessible through earlier commits or may already have been copied by another party.

    The exposed credential should be revoked or rotated immediately.

    The repository history should also be reviewed and, where appropriate, cleaned of the sensitive information.

    Deleting a file in a subsequent commit does not remove it from the previous commit history.

## 6. Markdown Fundamentals

### Question 16 — Heading hierarchy

What is the difference between the following Markdown headings?

```markdown
# Introduction
## Configuration
### Git Configuration
```

Why should heading levels generally not be skipped?

??? success "Reveal answer"

    The number of `#` characters determines the heading level.

    - `#`: Level 1 heading
    - `##`: Level 2 heading
    - `###`: Level 3 heading

    A consistent heading hierarchy improves document structure, accessibility and navigation. It also allows documentation tools to generate meaningful tables of contents.

    Heading levels should reflect the logical structure of the document rather than the desired font size.

### Question 17 — Inline code and fenced code blocks

What is the difference between inline code and a fenced code block? When should each be used?

What is the purpose of specifying a language identifier such as `bash` or `python` after the opening fence?

??? success "Reveal answer"

    Inline code is enclosed in single backticks and is suitable for commands, filenames, variables and short expressions appearing within a sentence.

    Fenced code blocks are enclosed in triple backticks and are suitable for standalone commands, multiline examples and scripts.

    The language identifier allows compatible Markdown renderers to apply syntax highlighting. It does not execute the code.

### Question 18 — Relative links

Consider the following directory structure:

```text
docs/
├── blog/
│   └── posts/
│       └── my-post.md
└── guides/
    └── development-environment.md
```

How would you create a Markdown link from `my-post.md` to `development-environment.md`?

??? success "Reveal answer"

    ```markdown
    [Development Environment](../../guides/development-environment.md)
    ```

    The first `../` moves from `posts/` to `blog/`.

    The second `../` moves from `blog/` to `docs/`.

    The remaining path identifies the target document.

    Relative links are resolved from the directory containing the source Markdown file.

### Question 19 — Images and alternative text

What is the difference between the following two Markdown expressions?

```markdown
[Development environment](../images/environment.png)

![Development environment](../images/environment.png)
```

What is the purpose of the text inside the square brackets?

??? success "Reveal answer"

    The first expression creates a clickable link to the image file.

    The second embeds the image directly into the document.

    For a link, the text inside the square brackets is the visible link label.

    For an embedded image, it provides alternative text, which is important for accessibility and can be displayed when the image cannot be loaded.

### Question 20 — Markdown tables

The following Markdown table does not render correctly. What is missing?

```markdown
| Command | Purpose |
| git status | Inspect repository status |
| git log | Inspect commit history |
```

??? success "Reveal answer"

    The separator row between the header and the table body is missing.

    The corrected table is:

    ```markdown
    | Command | Purpose |
    | --- | --- |
    | git status | Inspect repository status |
    | git log | Inspect commit history |
    ```

    The separator row identifies the preceding row as the table header in Markdown renderers that support pipe tables.

### Question 21 — Escaping special characters

You want the following text to appear literally in a rendered Markdown document:

```text
**important**
```

However, the Markdown renderer displays the word in bold without the asterisks.

How can you prevent Markdown from interpreting the asterisks as formatting instructions?

??? success "Reveal answer"

    One approach is to escape the special characters using backslashes:

    ```markdown
    \*\*important\*\*
    ```

    Alternatively, if the intention is to present Markdown syntax as a code example, use inline code:

    ```markdown
    `**important**`
    ```

    Escaping prevents Markdown from interpreting special characters as formatting instructions. Inline code additionally presents the content as a code expression.
    
## Further Reading

- [Technical Guide: Development Environment](../guides/development-environment.md)
- [Blog: Building a Development Environment I Can Trust](../blog/posts/building-my-development-environment.md)