---
date: 2026-12-06
categories:
  - Learning Journey
  - Development Environment
---

# Connecting GitHub to ChatGPT

Until now, whenever I wanted ChatGPT to review a blog post, a technical guide or a configuration file, I had to manually provide the relevant content. Although this approach worked, it limited ChatGPT's understanding of the project as a whole.

To improve this workflow, I decided to connect my GitHub repository to ChatGPT using the GitHub plugin.

<!-- more -->

## Connecting GitHub

The integration was relatively straightforward and involved the following steps:

1. Opening the ChatGPT settings and navigating to the Apps section.
2. Locating and connecting the GitHub plugin.
3. Authorising the integration through GitHub.
4. Restricting repository access to the Engineering Notebook project.
5. Configuring tool permissions in ChatGPT.
6. Verifying that the repository was accessible.

The connection was successfully verified by asking ChatGPT to list the repositories it could access.

## Security Considerations

An important consideration when connecting external applications is understanding the permissions granted to them. In this case, security is managed across three distinct levels.


| Level | Configuration |
| --- | --- |
| Repository scope | Engineering Notebook only |
| GitHub application permissions | Read and write |
| ChatGPT tool permissions | Allow read-only tools |

Rather than granting access to all my repositories, I restricted access to the Engineering Notebook. This follows the principle of least privilege, according to which an application should only be granted the access necessary for its intended purpose.

Within ChatGPT, I selected the `Allow read-only tools` option. This allows read operations without additional approval, while write operations require explicit authorization.

However, this setting does not alter the underlying permissions granted to the application by GitHub. The application retains read and write permissions at the GitHub level.

Therefore, the connection is not strictly read-only. Instead, write operations are subject to an additional approval mechanism within ChatGPT.

I also decided to adopt a read-only working policy. I will use AI to review repository content and to suggest improvements, while retaining responsibility for editing files, staging changes, creating commits and pushing them to GitHub.

Finally, the integration provides access to the remote repository, not to my local filesystem or uncommitted changes.

## Supplementary Documentation

- [Connecting ChatGPT to GitHub - Troubleshooting](../../guides/troubleshooting/connecting-github-to-chatgpt-troubleshooting.md)
- [Connecting CHatGPT to GitHub - Command Reference](../../guides/command-reference/connecting-github-to-chatgpt-commands.md)
- [Connecting ChatGPT to GitHub - Knowledge Check](../../knowledge-checks/connecting-github-to-chatgpt-knowledge-check.md)