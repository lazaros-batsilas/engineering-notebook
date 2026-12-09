---
description: Assess your understanding of GitHub integration with ChatGPT, authorization, repository access, security and AI-assisted repository review.
---

# GitHub Plugin – Knowledge Check

This knowledge check accompanies the blog post [Connecting GitHub to ChatGPT](../blog/posts/connecting-github-to-chatgpt.md).

## A. Conceptual Understanding

### A.1. Authentication and Authorization

What is the difference between authentication and authorization?

Does successfully connecting a GitHub account to ChatGPT necessarily establish access to every repository associated with that account?

??? success "Answer"

    Authentication establishes the identity associated with an account or connection.

    Authorization determines which resources can be accessed and which operations can be performed.

    Successfully connecting a GitHub account does not necessarily establish access to every repository.

    Repository accessibility depends on factors such as:

    - The authorized repository scope.
    - GitHub application permissions.
    - The user's repository access permissions.
    - The capabilities of the integration.

    Account connectivity and repository accessibility should therefore be verified separately.

### A.2. Permission and Security Layers

Consider the following configuration:

    Repository scope: Engineering Notebook only
    GitHub application permissions: Read and write
    ChatGPT tool permissions: Allow read-only tools
    Personal working policy: Read-only operations

Is this a strictly read-only integration?

Explain the purpose of each configuration layer.

??? success "Answer"

    No. The underlying GitHub application retains read and write permissions.

    The relevant security and operational layers are:

    | Layer | Purpose |
    | --- | --- |
    | Repository scope | Determines which repositories the application is authorized to access |
    | GitHub application permissions | Determine which operations are authorized at the GitHub level |
    | ChatGPT tool capabilities | Determine which operations the integration actually implements |
    | ChatGPT tool permissions | Determine which supported operations require user approval |
    | Personal working policy | Determines which operations the user intends to delegate |

    Under the approval configuration described in the blog post, read operations can proceed without additional approval, while supported write operations require approval.

    This does not revoke the underlying GitHub write permissions.

    Similarly, a personal instruction to perform only read operations does not constitute a technical security boundary.

    The available approval settings and tool capabilities may vary between product versions and workspaces.

### A.3. Principle of Least Privilege

Why is restricting the GitHub integration to the Engineering Notebook repository preferable to granting access to all repositories?

Does restricting repository scope eliminate all security concerns?

??? success "Answer"

    The principle of least privilege states that an application should receive only the access necessary for its intended purpose.

    Restricting access to the Engineering Notebook:

    - Reduces unnecessary exposure of unrelated repositories.
    - Limits the resources potentially affected by unintended operations.
    - Makes authorization easier to inspect and manage.

    However, repository scope alone does not eliminate all security concerns.

    Application permissions, tool approval settings, sensitive repository content and data usage settings must also be considered.

## D. Practical Application

### D.1. Establishing a Read-Only Review Workflow

You want ChatGPT to review the Engineering Notebook repository while retaining manual control over all modifications.

Describe how you would configure the integration and instruct ChatGPT.

??? success "Answer"

    **GitHub configuration**

    Restrict the application's repository scope to the Engineering Notebook.

    Inspect the permissions granted to the application.

    **ChatGPT configuration**

    Inspect the available tool approval settings and select an appropriate restrictive policy.

    In the configuration described in the blog post, this is:

    ```text
    Allow read-only tools
    ```

    **Working instructions**

    An appropriate prompt would be:

    ```text
    Review the Engineering Notebook repository using
    read-only operations.

    Do not modify files, create commits, push changes
    or create pull requests.

    Provide recommendations only.
    ```

    The project maintainer remains responsible for reviewing recommendations, editing files, staging changes, committing and pushing.

    Natural-language instructions complement technical permission controls but do not replace them.

### D.2. Conducting a Reliable Repository Review

You want ChatGPT to review all blog posts for technical inaccuracies, duplicated content and serious spelling errors.

Construct a prompt that minimizes the risk of incomplete or contextually inappropriate recommendations.

??? success "Answer"

    An example prompt is:

    ```text
    Review all Markdown files in docs/blog/posts/
    on the main branch of the repository
    lazaros-batsilas/engineering-notebook.

    Use read-only operations.

    Report only:

    - Technical inaccuracies.
    - Duplicated or accidentally deleted content.
    - Serious spelling errors.

    Inspect relevant supplementary documentation
    where necessary to verify technical claims.

    For each finding, provide the file path,
    affected section, explanation and proposed correction.

    List all files successfully reviewed and identify
    any files that could not be retrieved.

    Do not modify repository files.
    ```

    A reliable review should distinguish between:

    - Files successfully retrieved and reviewed.
    - Files only partially reviewed.
    - Files identified but not retrieved.
    - Files outside the completed review scope.

    Discovering a filename is not equivalent to reviewing its contents.

    Recommendations should be evaluated critically before implementation.

### D.3. Inspecting Repository Security

Before connecting a repository to an external application, you discover that it contains a local `.env` file with sensitive credentials.

How would you establish whether this file is ignored or tracked by Git?

What additional precautions are necessary?

??? success "Answer"

    Inspect the applicable ignore rule:

    ```bash
    git check-ignore -v .env
    ```

    Determine whether the file is currently tracked:

    ```bash
    git ls-files -- .env
    ```

    Inspect other tracked files:

    ```bash
    git ls-files
    ```

    Sensitive information may include:

    - API keys and access tokens.
    - Passwords.
    - Private SSH keys.
    - Confidential configuration files.

    An ignore rule does not automatically remove an already tracked file.

    Furthermore, removing a sensitive file from the current repository state does not necessarily remove it from previous commits.

    If credentials have been exposed, revoke or rotate them.

    These commands provide preliminary checks rather than a comprehensive security audit.

    Repository history and other potentially sensitive files should also be inspected.

## E. Troubleshooting

### E.1. Repository or File Retrieval Fails

ChatGPT indicates that GitHub is connected, but it cannot retrieve a particular Markdown file.

Describe a systematic procedure for investigating the problem without unnecessarily expanding the application's repository permissions.

??? success "Answer"

    **1. Verify repository discovery**

    ```text
    List the GitHub repositories accessible through
    the connected GitHub plugin.
    ```

    **2. Verify access to the intended repository**

    ```text
    Verify access to the repository
    lazaros-batsilas/engineering-notebook.
    ```

    **3. Request direct file retrieval**

    ```text
    Retrieve docs/blog/posts/connecting-github-to-chatgpt.md
    from the main branch of
    lazaros-batsilas/engineering-notebook.
    ```

    **4. Inspect the authorization configuration**

    Verify the GitHub account, application installation and authorized repository scope.

    **5. Investigate file-specific problems**

    Check for:

    - Incorrect file paths.
    - Incorrect branch names.
    - Recently renamed or deleted files.
    - Unsupported file formats or sizes.
    - Temporary retrieval problems.

    Repository discovery, repository search and direct file retrieval are distinct operations.

    A failed search does not necessarily establish that a file is inaccessible.

    Similarly, successfully listing a repository does not establish that all its contents can be retrieved.

    Avoid granting access to all repositories merely to resolve an isolated retrieval problem.

### E.2. ChatGPT Retrieves an Outdated File

You have modified a Markdown file locally, but ChatGPT continues to retrieve its previous contents from GitHub.

What could explain this discrepancy?

How would you investigate the problem?

??? success "Answer"

    The GitHub integration accesses the remote repository rather than the local working tree.

    The changes may be:

    - Unstaged.
    - Staged but not committed.
    - Committed locally but not pushed.
    - Published to a different branch.

    **Inspect local modifications**

    ```bash
    git status
    git diff
    git diff --staged
    ```

    **Inspect unpublished commits**

    ```bash
    git fetch origin
    git log origin/main..main --oneline
    ```

    **Identify the remote-tracking commit**

    ```bash
    git rev-parse origin/main
    ```

    If the intended changes have already been published, request a fresh retrieval:

    ```text
    Retrieve the current version of the specified file
    from the main branch of
    lazaros-batsilas/engineering-notebook.

    Do not rely on previously retrieved content.
    ```

    Where supported, specify a particular commit hash to identify an exact repository version.

    Alternatively, provide the local file directly to ChatGPT when reviewing unpublished changes.

    There is no need to publish unfinished work merely to make it available for AI-assisted review.

### E.3. Revoking Repository Access

You no longer want ChatGPT to access your GitHub repository.

What is the difference between disconnecting the integration in ChatGPT and revoking the application's authorization in GitHub?

Does either operation automatically delete previously retrieved repository content?

??? success "Answer"

    Disconnecting the integration in ChatGPT stops future access through the connected account.

    Revoking authorization in GitHub withdraws the application's access at the provider level.

    Depending on the intended outcome, this may involve:

    - Removing a repository from the authorized scope.
    - Uninstalling the relevant GitHub application.

    The GitHub application settings should be inspected directly to verify that the intended authorization has been withdrawn.

    Disconnecting or revoking access does not automatically delete repository content previously retrieved into conversations or saved files.

    Previously retrieved information must be managed separately through the relevant conversation, file and data management controls.
