## Troubleshooting and Diagnostics
### Github plugin

### A.1. The GitHub Plugin Is Unavailable

The GitHub plugin may not appear among the available integrations in ChatGPT.

Navigate to:

```text
Settings → Plugins (or Apps)
```

Search for GitHub and verify whether the integration is available.

Availability may depend on:

- The ChatGPT subscription plan.
- The selected workspace.
- The product interface being used.
- Workspace administrator restrictions.

The availability of an integration in one ChatGPT experience does not necessarily establish its availability in another.

### A.2. GitHub Is Connected but No Repositories Are Accessible

ChatGPT may indicate that GitHub is connected without being able to retrieve any repositories.

Verify the connection using the following prompt:

```text
List the GitHub repositories accessible through the connected GitHub plugin.
```

If the expected repository is missing, inspect:

- The GitHub account associated with the connection.
- The repositories authorized during application installation.
- The installation status of the GitHub application.
- Any outstanding authorization requirements.

In GitHub, navigate to:

```text
Settings → Applications → Installed GitHub Apps
```

Locate the relevant application and inspect its repository access configuration.

A successful account connection does not necessarily establish access to individual repositories.

### A.3. A Specific Repository Cannot Be Accessed

ChatGPT may successfully retrieve some repositories but fail to access the intended project.

Specify the complete repository identifier:

```text
Can you access the GitHub repository
lazaros-batsilas/engineering-notebook?
Use the connected GitHub plugin to verify access.
```

Using the complete `owner/repository` identifier helps distinguish repositories with similar names.

If access fails, verify that the repository is included in the application's authorized repository scope.

Newly authorized repositories may take several minutes to become available.

Avoid granting access to all repositories merely to resolve an accessibility problem affecting a single repository.

### A.4. The Repository Is Accessible but Individual Files Cannot Be Retrieved

Successfully identifying a repository does not necessarily establish that its contents can be retrieved.

Request the repository structure:

```text
List the directory structure of the Engineering Notebook
repository on the main branch.
```

Then request a specific file:

```text
Retrieve the current contents of mkdocs.yml from the
main branch of lazaros-batsilas/engineering-notebook.
```

Possible causes of retrieval failures include:

- An incorrect file path.
- An incorrect branch name.
- A renamed or deleted file.
- Unsupported file formats or file sizes.
- Temporary retrieval or authorization problems.

Distinguish between repository discovery, file discovery and successful content retrieval.

### A.5. Repository Search Does Not Find an Existing File

A repository search may fail to identify a file even though the file exists.

Search-based retrieval and direct file retrieval are different operations.

If the exact file path is known, request it explicitly:

```text
Retrieve docs/blog/posts/connecting-github-to-chatgpt.md
from the main branch of lazaros-batsilas/engineering-notebook.
```

If the path is unknown, request the repository structure first:

```text
List the Markdown files located in docs/blog/posts/.
```

GitHub's search index may not immediately reflect recently created or modified content.

A failed search does not necessarily indicate that the repository or file is inaccessible.

### A.6. GitHub Requests Read and Write Permissions

During application authorization, GitHub may indicate that the application requests both read and write permissions.

This does not necessarily contradict a read-only tool approval configuration within ChatGPT.

The distinction can be summarized as follows:

| Layer | Purpose |
| --- | --- |
| Repository scope | Determines which repositories the application can access. |
| GitHub application permissions | Determine the operations authorized at the GitHub level. |
| ChatGPT tool capabilities | Determine which operations the integration actually supports. |
| ChatGPT tool permissions | Determine which supported operations require user approval. |
| Personal working policy | Determines which operations the user intends to delegate. |

These layers are related but operate independently.

Selecting a read-only tool approval policy within ChatGPT does not modify the permissions granted to the application by GitHub.

Similarly, GitHub write permissions do not establish that the current ChatGPT integration supports write operations.

### A.7. Read-Only Tool Permissions Do Not Prevent All Write Requests

Depending on the available configuration, ChatGPT may offer the following permission settings:

| Setting | Behaviour |
| --- | --- |
| Always ask | Requires approval before reading information or performing actions. |
| Allow read-only tools | Allows reading without additional approval; supported write operations require approval. |
| Allow low-risk tools | Allows eligible low-risk operations without additional approval. |
| Allow all tools | Allows supported operations without additional approval, where available. |

The `Allow read-only tools` setting is an approval policy rather than an absolute prohibition of write operations.

For the Engineering Notebook project, the intended working policy is to delegate repository inspection and review while retaining manual control over modifications.

An appropriate instruction is:

```text
Review the repository using read-only operations.
Do not modify files, create commits, push changes
or create pull requests.
Provide recommendations only.
```

!!! warning
    A natural-language instruction is not a technical security boundary.
    It complements, but does not replace, application permissions and
    approval controls.

### A.8. The Plugin Has Access to More Repositories Than Intended

During authorization, the application may have been granted access to all repositories rather than a selected subset.

Inspect the application's repository access configuration in GitHub.

Where available, select:

```text
Only select repositories
```

Restrict access to the intended project:

```text
engineering-notebook
```

Save the configuration and verify the resulting scope:

```text
List the repositories authorized for the connected
GitHub application.
```

The GitHub application settings remain the authoritative source for verifying repository authorization.

A list returned by ChatGPT may be incomplete and should not be treated as a definitive security audit.

Restricting repository access follows the principle of least privilege.

### A.9. Recent Local Changes Are Not Visible to ChatGPT

After modifying a local Markdown file, ChatGPT may continue to retrieve its previous contents.

The GitHub integration accesses the remote repository rather than the local filesystem.

Inspect the local working tree:

```bash
git status
git diff
git diff --staged
```

These commands identify changes that have not yet been committed.

Refresh the remote-tracking references:

```bash
git fetch origin
```

Inspect commits that exist locally but are not present in the remote-tracking branch:

```bash
git log origin/main..main --oneline
```

Measure branch divergence:

```bash
git rev-list --left-right --count origin/main...main
```

Local changes become accessible through the GitHub integration only after they have been published to an accessible remote branch.

Alternatively, provide the local file directly to ChatGPT when reviewing unpublished changes.

### A.10. ChatGPT Retrieves an Unexpected Version of a File

A file may exist in multiple branches or may have changed since a previous review.

Inspect the current local branch:

```bash
git branch --show-current
```

Inspect the upstream relationship:

```bash
git branch -vv
```

Refresh the remote-tracking references:

```bash
git fetch origin
```

Identify the commit associated with the remote-tracking main branch:

```bash
git rev-parse origin/main
```

Request a fresh retrieval of the file:

```text
Retrieve the current version of mkdocs.yml from the
main branch of lazaros-batsilas/engineering-notebook.
Do not rely on previously retrieved content.
```

Where supported, specify a particular commit hash to identify an exact repository version.

Distinguish between:

- The local working tree.
- The staging area.
- The local branch.
- The remote-tracking branch.
- The actual remote branch.
- Content previously retrieved during a conversation.

These states do not necessarily contain identical content.

### A.11. ChatGPT Reviews Only Part of the Repository

A request to review an entire repository may result in only a subset of its files being inspected.

Possible reasons include:

- The scope of the request is too broad.
- Some files were not discovered during the search.
- Individual file retrieval failed.
- The review exceeded available processing limits.
- Some files use unsupported formats.

Divide the review into smaller, explicitly defined scopes.

For example:

```text
Review all Markdown files in docs/blog/posts/.
List the files successfully retrieved and reviewed,
as well as any files that could not be retrieved.
```

Then review other documentation sections separately.

A final review should distinguish between:

| Status | Meaning |
| --- | --- |
| Reviewed | The file contents were successfully retrieved and inspected. |
| Partially reviewed | Only part of the file contents was inspected. |
| Retrieval failed | The file was identified but could not be retrieved. |
| Not reviewed | The file was outside the completed review scope. |

Discovering a filename is not equivalent to reviewing its contents.

### A.12. ChatGPT Produces Recommendations Without Sufficient Context

A recommendation may be technically correct in isolation but inconsistent with the project's architecture, terminology or documentation conventions.

Provide explicit review criteria:

```text
Review the documentation for consistency with the
existing project structure and terminology.

Inspect the relevant configuration files, index files
and related documentation before suggesting changes.

Report the file path, affected section, identified
problem and proposed correction.
```

For the Engineering Notebook project, reviews may include:

- Grammatical and lexical accuracy.
- Technical correctness.
- Consistency of terminology.
- Broken or outdated references.
- Duplicated or accidentally deleted content.
- Consistency between blog posts and technical documentation.

AI-generated recommendations should be treated as proposals rather than authoritative corrections.

The project maintainer remains responsible for evaluating and implementing them.

### A.13. Repository Access Raises Privacy or Security Concerns

Before granting repository access, inspect the repository for information that should not be shared with external applications.

Examples include:

- API keys and access tokens.
- Passwords and credentials.
- Private SSH keys.
- Confidential configuration files.
- Proprietary or personal information.

Inspect tracked files:

```bash
git ls-files
```

Verify whether a sensitive local configuration file is ignored:

```bash
git check-ignore -v .env
```

Verify whether it is already tracked:

```bash
git ls-files -- .env
```

An ignore rule does not remove a file that has already been committed.

Removing a sensitive file from the current working tree does not necessarily remove it from repository history.

If credentials have been exposed, they should be revoked or rotated.

Repository access permissions and ChatGPT data usage settings are separate considerations and should both be reviewed.

### A.14. Disconnecting or Revoking GitHub Access

If the integration is no longer required, disconnect it through the ChatGPT settings:

```text
Settings → Plugins → GitHub → Disconnect
```

To revoke the application's repository authorization at the GitHub level, inspect:

```text
GitHub Settings → Applications → Installed GitHub Apps
```

Modify the authorized repository scope or uninstall the application if appropriate.

These operations serve different purposes:

| Operation | Purpose |
| --- | --- |
| Disconnect the account | Stop future access through the connected account in ChatGPT. |
| Restrict repository scope | Remove application access to selected repositories. |
| Uninstall the GitHub application | Remove the relevant GitHub application installation. |
| Delete a conversation | Remove the selected conversation through ChatGPT's deletion process. |

Disconnecting an integration does not automatically delete information previously retrieved into conversations or saved files.

After revoking access, verify the application configuration directly in GitHub.

This article accompanies the blog post [Connecting GitHub to ChatGPT](../../blog/posts/connecting-github-to-chatgpt.md)