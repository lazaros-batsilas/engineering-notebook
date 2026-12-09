---
description: Assess your understanding of Git history, detached HEAD, stash operations, historical file inspection and safe file restoration.
---

# Retrieving Deleted Files from Git History – Knowledge Check

This knowledge check accompanies the blog post [Retrieving Deleted Files from Git History](../blog/posts/retrieving-deleted-file.md).

## A. Conceptual Understanding

### A.1. Snapshots and reachability

A file was deleted three commits ago. Explain why its contents can remain recoverable and why recovery is not guaranteed for an unstaged, never committed file.

??? success "Answer"

    Earlier reachable snapshots retain the blob. Unrecorded content may never have entered the object database; staged or stashed content may be recoverable but is not guaranteed indefinitely.

### A.2. Detached work

A developer checks out an old commit, makes a new commit and switches back to main. Explain what happens to the new commit.

??? success "Answer"

    It is not automatically attached to main. Recover its hash from reflog if available and create a branch pointing to it before it becomes unreachable.

## B. Command Knowledge

### B.1. Inspection versus restoration

Compare `git show REV:path`, `git restore --source=REV -- path` and `git checkout REV -- path` in terms of working tree and index effects.

??? success "Answer"

    Show prints historical content without modifying either. Restore defaults to working tree only unless --staged is used. Checkout with a revision and path updates both index and working tree.

## C. Output Interpretation

### C.1. Deletion commit

`git log --diff-filter=D -- docs/a.md` identifies commit D. Why might `git show D:docs/a.md` fail, and which revision should be inspected first for an ordinary single-parent deletion?

??? success "Answer"

    D records the snapshot after deletion. Inspect `D^:docs/a.md` to read the parent snapshot. For merges, inspect the appropriate parent explicitly.

### C.2. Stash scope

A developer stashes tracked changes and switches revisions, but an untracked file remains. Explain the result.

??? success "Answer"

    Default stash does not include untracked files. Use `git stash push -u` if those should be preserved; ignored files require separate handling or -a.

## D. Practical Application

### D.1. Non-destructive recovery

Retrieve an old version of a file whose current version has uncommitted edits, without touching the index or working tree.

??? success "Answer"

    Locate the revision with `git log --all -- path`, inspect with `git show REV:path`, save to a new temporary destination, compare with diff and only restore intentionally after preserving current work.

### D.2. Selective restoration

Restore one deleted file from an old commit while retaining all newer changes elsewhere.

??? success "Answer"

    Verify status and target revision, use `git restore --source=REV -- path`, inspect the restored file, stage only that path and review staged diff before committing.

## E. Troubleshooting

### E.1. Historical path mismatch

A file is visible in an old commit but `git show REV:current/path.md` fails after a rename. Diagnose.

??? success "Answer"

    Paths are interpreted in the selected snapshot. Inspect `git ls-tree -r --name-only REV`, use `git log --follow -- current/path.md` for rename history and retrieve using the historical path.
