---
description: Assess your understanding of GitHub integration with ChatGPT, authorization, repository access, security and AI-assisted repository review.
---

# GitHub Plugin – Knowledge Check

This knowledge check accompanies the blog post [Connecting GitHub to ChatGPT](../blog/posts/connecting-github-to-chatgpt.md).

## A. Conceptual Understanding

### A.1. Permission boundaries

An integration has provider-level write permission but only read tools are enabled. Assess the claim that it is strictly read-only.

??? success "Answer"

    Two permission layers must be distinguished:

    - **Provider-level permissions:** Define the operations that the integration is authorized to perform on GitHub.
    - **Tool-level permissions:** Define the operations exposed to ChatGPT through the plugin.

    In my current GitHub plugin configuration, I have enabled only read tools in ChatGPT. However, the GitHub authorization screen indicates that the integration has both read and write permissions.

    The integration is operationally read-only but not strictly read-only at the authorization level.

## C. Output Interpretation

### C.1. Partial access

Repository listing using the plugin succeeds but a file fetch returns not found. Identify plausible causes without assuming the file is absent.

??? success "Answer"

    A successful repository listing followed by a failed file retrieval does not necessarily indicate that the file is absent.

    Plausible causes include:

    - **Incorrect file path:** The requested path may contain a typo, incorrect capitalization or an incorrect directory prefix.
    - **Revision mismatch:** The repository listing and file retrieval may refer to different branches, commits or tags.
    - **Outdated listing:** The file may have been renamed, moved or deleted since the listing was retrieved.
    - **Permission restrictions:** The integration may have sufficient permissions to list the repository but insufficient permissions to retrieve its contents.
    - **Integration limitations:** The file retrieval tool may not support certain file types, sizes or repository structures.
    - **API or integration errors:** A temporary service failure or incorrect request construction may prevent retrieval.

    To diagnose the problem:

    1. Verify the exact file path against the repository listing.
    2. Ensure that both operations reference the same branch or commit.
    3. Check the integration's permissions.
    4. Attempt to retrieve another file from the same directory.
    5. Verify the file's existence directly through GitHub or the local repository.

    A failed retrieval establishes only that the requested operation was unsuccessful. It does not, by itself, establish that the file does not exist.

### C.2. Stale evidence

Two reviews disagree about a file. One cites main and the other a commit hash. Explain how to reconcile them.

??? success "Answer"

    The disagreement may arise because the two reviews refer to different repository snapshots.

    The `main` branch is a movable reference that advances as new commits are introduced, whereas a commit hash identifies a specific, immutable snapshot.

    To reconcile the two reviews:

    1. Identify the exact commit hash that `main` pointed to when the first review was conducted.
    2. Verify that both reviews refer to the same file path.
    3. Inspect the file in both revisions using `git show REV:path`.
    4. Compare the file across the two revisions using:

        `git diff REV1 REV2 -- path`

    **Since branches such as main are dynamic, repository reviews should reference specific commit hashes rather than branch names alone.**

## D. Practical Application

### D.1. Review completeness

Design a link audit that distinguishes verified links from inaccessible targets.

??? success "Answer"

    1. Identify the exact commit hash against which the link audit will be conducted.
    2. Retrieve the repository structure and identify all Markdown files containing internal links.
    3. Extract the links from each successfully retrieved file.
    4. Resolve relative paths based on the directory containing the source Markdown file.
    5. Verify that each target file exists in the specified revision.
    6. Retrieve the target file and verify:
        - The existence of the referenced heading anchor, if applicable.
        - The relevance of the target content to the source document.
        - The consistency between the link text and the target content.
    7. Classify each link into one of the following categories:
        - **Verified:** The target is accessible, structurally valid and semantically correct.
        - **Broken:** The target path or heading anchor is confirmed to be invalid.
        - **Semantically incorrect:** The link resolves successfully but points to an unintended document or section.
        - **Inaccessible:** The target cannot be retrieved due to permission restrictions, integration limitations or retrieval errors.
    8. Run `mkdocs build --strict` as an additional structural validation mechanism.
    9. Produce an audit report containing the source file, link destination, verification status and any recommended corrections.
    10. Explicitly document any files that could not be inspected and therefore remain outside the verified scope of the audit.

    An inaccessible target must not automatically be classified as a broken link. Similarly, a successful build or repository listing does not establish that a link is semantically correct.

    The final report must distinguish verified findings from unresolved cases and must not claim comprehensive coverage unless all relevant files and links have been successfully inspected.

    Inventory Markdown files, resolve relative paths against their source directories, check targets and anchors at a fixed ref, and report missing or unverified targets separately.

## E. Troubleshooting

### E.1. Revocation

Disconnecting the integration does not remove previously retrieved source text. Explain the separate actions required.

??? success "Answer"

    Disconnecting an integration prevents future access through that connection but does not automatically delete information previously retrieved from the external service.

    The following actions must be distinguished:

    - Disconnecting the integration: Prevents further retrieval through the existing connection.

    - Revoking provider-level authorization: Removes the permissions granted to the integration on the external service, such as GitHub.

    - Deleting conversation history: Removes conversations containing previously retrieved source text.

    - Deleting stored files: Removes any separately retained copies of retrieved documents or generated artifacts.

    - Updating memory: Removes relevant information from the memory summary and requires deleting the original conversations and other sources containing that information.

    Deleting conversations schedules their permanent deletion within 30 days, subject to applicable legal, security and retention exceptions. Archiving conversations is not equivalent to deleting them. 

    Key principle: Access revocation and data deletion are separate operations. Revoking access prevents future retrieval, whereas data deletion addresses information that has already been retrieved and retained.
