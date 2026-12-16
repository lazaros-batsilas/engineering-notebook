---
description: Assess your understanding of Git remotes, remote-tracking references, upstream relationships, revision ranges and branch synchronization.
---

# Git Remotes – Knowledge Check

This knowledge check accompanies the blog post [Understanding Git Remotes Beyond Push and Pull](../blog/posts/understanding-git-remotes.md).

## A. Conceptual Understanding

### A.1. Independent references

Remote main advances while local main and origin/main remain unchanged. Explain why all three can legitimately disagree and what fetch changes.

??? success "Answer"

    Both `main` and `origin/main` reside in the local repository, whereas the remote `main` branch resides on the remote server. When someone pushes new commits to the remote `main` branch, its reference is updated to point to the latest commit, while the local `main` and `origin/main` references remain unchanged.

    Running `git fetch origin` downloads the missing objects and updates `origin/main` to reflect the current state of the remote `main` branch. In this sense, fetching synchronises the local repository's knowledge of the remote repository without modifying the local `main` branch, the working tree or the staging area.

    To inspect the current commit referenced by the remote `main` branch without updating the local remote-tracking reference, use:

    ```bash
    git ls-remote origin refs/heads/main
    ```


### A.2. Upstream semantics

A branch named experiment tracks origin/main. Does its name determine what pull integrates or what push updates?

??? success "Answer"

    No. The local branch name does not determine what git pull integrates, and it does not necessarily determine what git push updates.

    Suppose the local branch `experiment` tracks `origin/main`:

    - Pulling

    Git fetches changes from origin and integrates the remote main branch into the local experiment branch, using the configured integration strategy.

    - Pushing

    The behaviour depends on the push.default configuration, assuming no explicit push refspec or other overriding configuration.
    
        - simple    Refuses to push because the local and upstream branch names differ, assuming the push remote is the upstream remote.
        - upstream	Pushes experiment to remote main.
        - current	Pushes experiment to remote experiment.
        - matching	Pushes local branches that have identically named branches on the remote.
        - nothing	Refuses to push without an explicit refspec.


## B. Command Knowledge

### B.1. Revision ranges

Choose commands to list commits exclusive to each side of main and origin/main and to count them in one operation.

??? success "Answer"

    - `git log main..origin/main` lists remote-only commits. 
    - `git log origin/main..main` lists local-only commits.
    - `git rev-list --left-right --count main...origin/main` counts local-only commits and then remote-only commits.

### B.2. Live versus cached state

Which commands distinguish the server default branch from the locally cached default branch without changing either?

??? success "Answer"

    - `git ls-remote --symref origin HEAD` queries the server
    - `git symbolic-ref refs/remotes/origin/HEAD` reads the local symbolic reference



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

    1. Inspect and preserve local work

        - git status
        - git branch -vv
        - git stash push -u -m "Before integrating remote main" # If local changes must be saved
        - git branch backup-main main

    2. Fetch and diagnose divergence

        - git fetch origin
        - git log --oneline --graph --decorate main origin/main
        - git log --oneline main..origin/main
        - git log --oneline origin/main..main
        - git rev-list --left-right --count main...origin/main

    3. Integrate remote changes

        - git switch main
        - git rebase origin/main or git merge origin/main

        Continue or abort, depending on the chosen strategy

    4. Resolve conflicts, if necessary

        - git status
        - git diff
        - git add <resolved-file\>

    5. Verify the integration

        - git status
        - git log --oneline --graph --decorate --all
        - git rev-list --left-right --count main...origin/main

    6. Restore stashed changes, if applicable

        git stash list
        git stash apply --index stash@{0}
        git status
        git diff

    7. Validate and push

        mkdocs build --strict
        git push origin main

    8. Remove the safety branch

        git branch -d backup-main

### D.2. Remote default migration

The server changes its default branch from master to main. Update local remote metadata without renaming or deleting local branches.

??? success "Answer"

    1. Inspect the server's default branch

        - `git ls-remote --symref origin HEAD`

            Expected output:
            `ref: refs/heads/main    HEAD`


    2. Inspect the locally cached default branch
    
        - `git symbolic-ref --short refs/remotes/origin/HEAD`

            Expected output before synchronisation:
            `origin/master`


    3. Fetch the latest remote references
        
        - `git fetch origin`

            This ensures that origin/main exists locally, assuming the configured fetch refspec includes it.

    4. Synchronise the default branch metadata
        
        - `git remote set-head origin -a`

            The -a (--auto) option queries the remote server to determine its default branch and updates origin/HEAD accordingly.

            Alternatively, if the new default branch is already known, set it explicitly:
            `git remote set-head origin main`


    5. Verify the changes

        - `git symbolic-ref --short refs/remotes/origin/HEAD`
        - `git branch -vv`


            The symbolic reference should now point to:
            `origin/main`

## E. Troubleshooting

### E.1. Unexpected ahead count

Git status reports ahead 2, but the remote website shows newer commits. Explain and verify.

??? success "Answer"

    git status compares the current local branch with its locally stored upstream reference, not with the actual branch on the remote server.

    If main tracks origin/main, the message ahead 2 means that local main contains two commits absent from the locally cached origin/main. However, origin/main may be outdated because new commits have been pushed to the server since the last fetch.

    To synchronise the local remote-tracking reference with the corresponding branch on the remote server, run `git fetch`.

### E.2. Deleted remote branch

A remote branch disappears from GitHub but remains in `git branch -r`. Remove only obsolete tracking references.

??? success "Answer"

    1. Inspect the local remote-tracking references
    `git branch -r`


    2. Inspect the branches that actually exist on the remote server
    `git ls-remote --heads origin`


    3. Preview which obsolete references would be removed
    `git remote prune origin --dry-run`


        This command identifies obsolete remote-tracking references without deleting them.

    4. Remove obsolete remote-tracking references
    `git remote prune origin`


        Alternatively, fetch the latest remote changes and prune obsolete references in a single operation:
        `git fetch --prune origin`


    5. Verify the result
    `git branch -r`
    `git branch -vv`