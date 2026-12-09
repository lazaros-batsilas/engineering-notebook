---
description: Assess your understanding of Git remotes, remote-tracking references, upstream relationships, revision ranges and branch synchronization.
---

# Git Remotes – Knowledge Check

This knowledge check accompanies the blog post [Understanding Git Remotes Beyond Push and Pull](../blog/posts/understanding-git-remotes.md).

## A. Conceptual Understanding

### A.1. Independent references

Remote main advances while local main and origin/main remain unchanged. Explain why all three can legitimately disagree and what fetch changes.

??? success "Answer"

    Remote main lives on the server; main and origin/main are local references. Fetch updates configured remote-tracking references without integrating changes into local main.

### A.2. Upstream semantics

A branch named experiment tracks origin/main. Does its name determine what pull integrates or what push updates?

??? success "Answer"

    No. Pull normally uses the configured upstream; push depends on push.default, push refspecs and other configuration. Inspect `git branch -vv` and remote configuration.

## B. Command Knowledge

### B.1. Revision ranges

Choose commands to list commits exclusive to each side of main and origin/main and to count them in one operation.

??? success "Answer"

    `git log main..origin/main` lists remote-only commits; reverse the operands for local-only. `git rev-list --left-right --count main...origin/main` counts local-only then remote-only.

### B.2. Live versus cached state

Which commands distinguish the server default branch from the locally cached default branch without changing either?

??? success "Answer"

    `git ls-remote --symref origin HEAD` queries the server; `git symbolic-ref refs/remotes/origin/HEAD` reads the local symbolic reference.

## C. Output Interpretation

### C.1. Divergence

After fetch, `git rev-list --left-right --count origin/main...main` returns `3 2`. Can a fast-forward of main to origin/main preserve both histories?

??? success "Answer"

    Three commits are remote-only and two local-only. Neither tip is an ancestor of the other; a fast-forward alone cannot integrate both. Merge or rebase according to policy.

### C.2. Stale upstream

`git branch -vv` reports `[origin/topic: gone]` after pruning. Does this prove local commits were deleted?

??? success "Answer"

    No. The configured upstream reference is absent locally. The local branch and its reachable commits remain. Inspect `git log topic` and query remote heads.

## D. Practical Application

### D.1. Safe synchronization

Local main contains unpublished commits and the remote has advanced. Design a diagnostic and integration workflow that preserves local work.

??? success "Answer"

    Check status, fetch, inspect both exclusive ranges and graph. Preserve uncommitted changes if needed. Merge or rebase unpublished commits according to policy; test and inspect the resulting graph before pushing.

### D.2. Remote default migration

The server changes its default branch from master to main. Update local remote metadata without renaming or deleting local branches.

??? success "Answer"

    Fetch origin, inspect server HEAD, run `git remote set-head origin --auto`, verify the symbolic reference. This does not rename local branches.

## E. Troubleshooting

### E.1. Unexpected ahead count

Git status reports ahead 2, but the remote website shows newer commits. Explain and verify.

??? success "Answer"

    Status compares against cached upstream. Fetch, then inspect status and symmetric difference. The original count may have been accurate relative to stale metadata.

### E.2. Deleted remote branch

A remote branch disappears from GitHub but remains in `git branch -r`. Remove only obsolete tracking references.

??? success "Answer"

    Compare `git ls-remote --heads origin` with local tracking refs, inspect refspecs, then `git fetch --prune origin`. Verify local branches remain.
