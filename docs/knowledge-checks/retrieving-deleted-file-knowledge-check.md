---
description: Assess your understanding of Git history, detached HEAD, stash operations, historical file inspection and safe file restoration.
---

# Retrieving Deleted Files from Git History – Knowledge Check

This knowledge check accompanies the blog post [Retrieving Deleted Files from Git History](../blog/posts/retrieving-deleted-file.md).

## A. Conceptual Understanding

### A.1. Snapshots and reachability

A file was deleted three commits ago. Explain why its contents can remain recoverable and why recovery is not guaranteed for an unstaged, never committed file.

??? success "Answer"

    When the deletion of a file is committed, its contents remain available as long as at least one earlier commit containing the file remains reachable. A commit can become unreachable as a result of operations such as:

        - `git reset`
        - `git rebase`
        - `git commit --amend`
        - Branch deletion
        - History filtering

    Even then, unreachable commits and their associated objects may temporarily remain recoverable through the reflog or directly from the object database. Eventually, Git's garbage collection may remove them.

    For uncommitted content, recovery depends on whether Git has previously stored it in its object database:

    - **Unstaged content:** Deleted content that has never been staged, committed or stashed cannot be recovered through Git.
    - **Staged content:** The content is stored as [a blob object](#a2-github-blobs) and remains recoverable until that object is removed from the object database.
    - **Stashed content:** The content remains recoverable while the stash is retained and potentially even after it is dropped, until its associated objects are removed by garbage collection.


### A.2. GitHub blobs

What is a blob and how can we obtain access to it?


??? success "Answer"
    A **blob (Binary Large Object)** is a Git object that stores the contents of a file. It contains only the file's content, without information about its filename, directory path, permissions or timestamps. Blobs are immutable, content-addressable and can be created independently of commits by staging a file (`git add`).

    A useful command for listing the blobs referenced by the current commit, including those in subdirectories, is:

    ```bash
    git ls-tree -r HEAD
    ```

    Once the hash of the desired blob has been identified, its contents can be retrieved using:

    ```bash
    git cat-file -p <hash>
    ```
  

### A.3. Detached work

A developer checks out an old commit, makes a new commit and switches back to main. Explain what happens to the new commit.

??? success "Answer"
    The new commit is created in a detached HEAD state and is not automatically attached to main. After switching back to main, the commit becomes unreachable from branch references, assuming no other reference points to it.

    However, it remains temporarily recoverable through the reflog. The developer can retrieve its hash and create a new branch pointing to it:

    ```bash
    git reflog
    git branch recovered-branch <commit-hash>
    ```

    If the commit is no longer protected by the reflog or any other reference, it eventually becomes eligible for garbage collection.

## B. Command Knowledge

### B.1. Inspection versus restoration

Compare the following commands in terms of working-tree and index effects:

    - `git show REV:path`
    - `git restore --source=REV -- path`
    - `git checkout REV -- path`

??? success "Answer"

    `git show HEAD~3:README.md`: Displays the contents of README.md from revision HEAD~3 without modifying the working tree or the index.

    `git restore --source=HEAD~3 -- README.md`: Restores the specified version of README.md to the working tree, leaving the index unchanged. Any differences from the index appear as unstaged changes.

    `git checkout HEAD~3 -- README.md`: Restores the specified version of README.md to both the working tree and the index. Any differences from HEAD appear as staged changes.

    The modern equivalent of the third command, for a file present in the specified revision, is:

    git restore --source=HEAD~3 --staged --worktree -- README.md

### B.2. What is the difference between the working tree and the index?

??? success "Answer"

    The working tree contains the current state of the local files, whereas the index (staging area) represents the snapshot prepared for the next commit.

    When we modify `README.md`, the changes are reflected in the working tree but not in the index. When we stage the file using `git add README.md`, the index is updated to reflect its current contents, while the working tree remains unchanged.

    Any subsequent modifications to the file affect only the working tree until they are staged again.


## C. Output Interpretation

### C.1. Deletion commit

`git log --diff-filter=D -- docs/a.md `identifies commit hash `<HASH>`. Why might `git show <HASH>:docs/a.md` fail, and which revision should be inspected first for an ordinary single-parent deletion?

??? success "Answer"

    The `--diff-filter=D` option restricts the commit history to commits in which the specified file was deleted. Since the deletion commit no longer contains `docs/a.md`, attempting to display its contents from that revision fails.

    Instead, we should inspect the parent of the deletion commit, where the file still exists:

    `git show <HASH>^:docs/a.md`

    The `^` suffix refers to the first parent of the specified commit.

### C.2. Stash scope

A developer stashes tracked changes and switches revisions, but an untracked file remains. Explain the result.

??? success "Answer"

    By default, `git stash` does not include untracked files. Use `git stash push -u` to preserve them as well. The `git stash push` command is the explicit form of `git stash` and supports additional options, such as specifying individual file paths.

## D. Practical Application

### D.1. Non-destructive recovery

Retrieve an earlier version of a file containing uncommitted changes without modifying the index or the working tree.

??? success "Answer"

    1. Locate the revision with `git log --all -- path`
    2. Inspect with `git show REV:path` redirecting output to a temporary file
    3. Compare with diff or perform any other operation
    4. Restore intentionally after preserving current work

### D.2. Selective restoration

Restore one deleted file from an old commit while retaining all newer changes elsewhere.

??? success "Answer"

    1. Verify status and target revision `git log --diff-filter=D -- path` [(see above)](#c1-deletion-commit)
    2. Use `git restore --source=REV -- path` [(see above)](#b1-inspection-versus-restoration)
    3. Inspect the restored file and stage.

## E. Troubleshooting

### E.1. Historical path mismatch

A file is visible in an old commit but `git show REV:current/path.md` fails after a rename. Diagnose.

??? success "Answer"

    A problem may arise when a file is renamed or moved. Suppose the file was originally located at `old/path.md` but is now located at `current/path.md`.

    The command `git log -- current/path.md` does not normally trace the file's history beyond the rename. To include its history under the previous path, use:

    ```bash
    git log --follow -- current/path.md
    ```

    The `--follow` option works with a single file path and relies on Git's rename detection heuristics. It is not guaranteed to detect every rename, particularly when substantial changes to the file's contents accompany it.

    Once the historical path has been identified, the file's contents can be retrieved using:

    ```bash
    git show REV:old/path.md
    ```