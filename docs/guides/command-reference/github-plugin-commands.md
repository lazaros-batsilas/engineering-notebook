## Comprehensive Command Reference
### GitHub plugin

### B.1. ChatGPT Integration Management

| Operation | Description |
| --- | --- |
| `Settings → Plugins` | Access installed and available integrations. |
| `GitHub → Connect` | Initiate GitHub account authorization. |
| `GitHub → Permissions` | Inspect and configure available tool approval settings. |
| `Allow read-only tools` | Allow reading without additional approval while requiring approval for supported write operations. |
| `Always ask` | Require approval before accessing information or performing actions. |
| `GitHub → Disconnect` | Disconnect the associated GitHub account. |

Interface labels and available options may vary depending on the product version, account and workspace.

### B.2. GitHub Application Management

| Operation | Description |
| --- | --- |
| `Settings → Applications` | Inspect application authorizations and installations. |
| `Installed GitHub Apps` | Display installed GitHub applications. |
| `Configure` | Inspect or modify an application's installation configuration. |
| `Only select repositories` | Restrict application access to selected repositories. |
| `All repositories` | Grant application access across the applicable repository scope. |
| `Uninstall` | Remove the relevant application installation. |

### B.3. Repository Discovery and Accessibility Prompts

| Prompt | Purpose |
| --- | --- |
| List the GitHub repositories accessible through the connected GitHub plugin. | Verify repository discovery. |
| Can you access `lazaros-batsilas/engineering-notebook` through the GitHub plugin? | Verify access to a specific repository. |
| List the repositories authorized for the connected GitHub application. | Inspect the repository scope visible through the integration. |
| List the directory structure of the repository on the `main` branch. | Inspect the remote project structure. |
| List the Markdown files located in `docs/blog/posts/`. | Discover files within a specific directory. |

Repository authorization should also be verified directly through GitHub application settings.

### B.4. File Retrieval Prompts

| Prompt | Purpose |
| --- | --- |
| Retrieve the current contents of `mkdocs.yml` from the `main` branch. | Retrieve a specific configuration file. |
| Retrieve `docs/blog/posts/connecting-github-to-chatgpt.md` from the `main` branch. | Retrieve a file using its exact repository path. |
| Retrieve the current version of the file without relying on previously retrieved content. | Request a fresh retrieval. |
| Retrieve the specified file at commit `<commit-hash>`. | Request an exact repository version, where supported. |
| List the files that could not be retrieved. | Identify incomplete retrieval operations. |

### B.5. Repository Review Prompts

| Prompt | Purpose |
| --- | --- |
| Review the repository using read-only operations. | Establish the intended review policy. |
| Do not modify files, create commits, push changes or create pull requests. | Explicitly restrict the requested workflow to inspection. |
| Review all Markdown files in `docs/blog/posts/`. | Define a specific review scope. |
| Inspect the relevant configuration files, index files and related documentation before suggesting changes. | Request a context-aware review. |
| Report the file path, affected section, identified problem and proposed correction. | Establish a structured reporting format. |
| List the files successfully reviewed and those that could not be retrieved. | Verify review coverage. |
| Review the documentation for consistency with the existing project structure and terminology. | Evaluate consistency across related documents. |

Natural-language instructions do not replace technical authorization or permission controls.

### B.6. Local Working Tree and Staging Area Diagnostics

| Command | Description |
| --- | --- |
| `git status` | Display the current branch and the state of the working tree and staging area. |
| `git diff` | Inspect unstaged changes to tracked files. |
| `git diff --staged` | Inspect staged changes relative to HEAD. |

These commands help determine whether modifications exist only in the local repository.

### B.7. Branch and Remote Synchronization Diagnostics

| Command | Description |
| --- | --- |
| `git branch --show-current` | Display the name of the current local branch. |
| `git branch -vv` | Display local branches, commit information and upstream relationships. |
| `git fetch origin` | Refresh remote-tracking references without integrating changes into the local branch. |
| `git log origin/main..main --oneline` | Display commits reachable from the local main branch but not from its remote-tracking counterpart. |
| `git rev-list --left-right --count origin/main...main` | Count commits exclusive to the remote-tracking and local branches, respectively. |
| `git rev-parse origin/main` | Display the commit hash associated with the locally stored remote-tracking reference. |

Remote-tracking references should be refreshed before using them to draw conclusions about the remote repository.

### B.8. Repository Security Diagnostics

| Command | Description |
| --- | --- |
| `git ls-files` | List tracked files in the Git index. |
| `git check-ignore -v .env` | Identify the ignore rule, if any, that applies to the specified untracked configuration file. |
| `git ls-files -- .env` | Verify whether the specified configuration file is tracked by Git. |

These commands provide preliminary repository security checks.

They do not constitute a comprehensive secret-scanning or repository history audit.

### B.9. Permission and Access Terminology

| Term | Description |
| --- | --- |
| Authentication | Verification of the identity associated with an account or connection. |
| Authorization | Granting permission to access specified resources or perform operations. |
| Repository scope | The set of repositories included in an application's authorization. |
| Application permissions | The operations authorized for an application at the provider level. |
| Tool capabilities | The operations implemented and exposed by an integration. |
| Tool permissions | Settings determining when supported operations require user approval. |
| Read-only operation | An operation that retrieves information without modifying the source resource. |
| Write operation | An operation that creates, modifies or deletes a source resource. |
| Principle of least privilege | Restricting access and permissions to those necessary for the intended purpose. |
| Revocation | Withdrawal of previously granted authorization. |

### B.10. Repository State Terminology

| Term | Description |
| --- | --- |
| Working tree | The files currently present in the local project directory. |
| Staging area | The content prepared for inclusion in the next commit. |
| Local branch | A locally stored reference to a commit. |
| Remote-tracking branch | A locally stored reference representing the last recorded state of a remote branch. |
| Remote branch | A branch reference maintained by the remote repository. |
| Repository search | Discovery of repository content using search criteria. |
| File retrieval | Retrieval of the contents of a specific repository file. |
| Review coverage | The set of files or sections actually retrieved and inspected during a review. |

This article accompanies the blog post [Connecting GitHub to ChatGPT](../../blog/posts/connecting-github-to-chatgpt.md)
