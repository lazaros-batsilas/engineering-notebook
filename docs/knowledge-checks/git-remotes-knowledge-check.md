---
description: Assess your understanding of Git remotes, remote-tracking references, upstream relationships, revision ranges and branch synchronization.
---

# Git Remotes – Knowledge Check

This knowledge check accompanies the blog post [Understanding Git Remotes Beyond Push and Pull](../blog/posts/understanding-git-remotes.md).

## A. Conceptual Understanding

### A.1. Fundamental Git Constructs

Explain the differences between the following constructs:

- `HEAD`
- `main`
- `origin`
- `origin/main`
- `origin/HEAD`
- `refs/heads/main` on the remote repository

Which of these constructs exist locally?

??? success "Answer"

    | Construct | Description |
    | --- | --- |
    | `HEAD` | Normally a symbolic reference identifying the currently checked-out local branch |
    | `main` | Local branch pointing to a commit |
    | `origin` | Named configuration identifying a remote repository |
    | `origin/main` | Remote-tracking reference representing the last locally recorded state of the remote `main` branch |
    | `origin/HEAD` | Symbolic reference identifying the locally recorded default branch of the remote repository |
    | Remote `refs/heads/main` | Actual branch reference maintained by the remote repository |

    All constructs listed above exist locally except the explicitly identified branch reference on the remote repository.

    Unlike `main` and `origin/main`, `origin` is not a branch and does not point to a commit.

    In a detached HEAD state, `HEAD` points directly to a commit rather than to a local branch.

### A.2. Upstream Relationships

What does it mean for a local branch to have `origin/main` configured as its upstream?

Does this relationship automatically keep the two branches synchronized?

??? success "Answer"

    An upstream relationship associates a local branch with another reference, commonly a remote-tracking branch.

    Git uses this relationship to:

    - Report whether the local branch is ahead of or behind its upstream.
    - Determine the default integration target for operations such as `git pull`.
    - Help determine the default push destination, depending on the push configuration.

    The relationship does not automatically synchronize the branches.

    Remote-tracking references must be refreshed, and changes must be integrated or published through appropriate Git operations.

### A.3. Fetching, Querying and Integrating

Explain the differences between:

- `git fetch origin`
- `git ls-remote origin`
- `git pull`

Which operations modify locally stored references or integrate changes into the current branch?

??? success "Answer"

    **git fetch origin**

    Downloads the required Git objects and normally updates the corresponding remote-tracking references.

    It does not integrate the fetched changes into the current local branch.

    **git ls-remote origin**

    Queries reference information directly from the remote repository.

    It does not update local remote-tracking references or download the corresponding commit history.

    **git pull**

    Fetches changes and then attempts to integrate the relevant fetched history into the current branch.

    The integration behaviour depends on the selected strategy and Git configuration.

### A.4. Commit Reachability and Revision Ranges

What does it mean for a commit to be reachable from a branch reference?

Explain the following revision ranges when used with `git log` or `git rev-list`:

- `A..B`
- `B..A`
- `A...B`

Is the three-dot notation symmetric?

??? success "Answer"

    A commit is reachable from a reference if it is the commit identified by that reference or can be reached by following its parent relationships.

    | Notation | Selected commits |
    | --- | --- |
    | `A..B` | Commits reachable from B but not from A |
    | `B..A` | Commits reachable from A but not from B |
    | `A...B` | Commits reachable from either A or B, but not from both |

    If R(A) and R(B) represent the sets of commits reachable from A and B:

    - `A..B` corresponds to R(B) minus R(A).
    - `B..A` corresponds to R(A) minus R(B).
    - `A...B` corresponds to their symmetric difference.

    Reversing the references in a three-dot commit-selection expression selects the same set of commits.

    However, left-right markers and counts depend on the order of the references.

## B. Command Knowledge

### B.1. Inspecting Local Configuration and References

Provide the commands required to:

1. List configured remotes and their fetch and push URLs.
2. List local branches with their upstream relationships.
3. List remote-tracking references.
4. List both local branches and remote-tracking references.
5. Inspect repository-specific configuration entries associated with `origin`.

??? success "Answer"

    ```bash
    git remote -v
    git branch -vv
    git branch -r
    git branch -a
    git config --local --get-regexp '^remote\.origin\.'
    ```

    All these commands retrieve locally stored information without querying the remote repository.

### B.2. Querying the Remote Repository

Provide the commands required to:

1. Query all advertised references on `origin`.
2. Query only remote branch references.
3. Query the actual remote `main` branch.
4. Determine the default branch of the remote repository.

??? success "Answer"

    ```bash
    git ls-remote origin
    git ls-remote --heads origin
    git ls-remote --heads origin main
    git ls-remote --symref origin HEAD
    ```

    These commands communicate directly with the remote repository.

    They do not update locally stored remote-tracking references.

### B.3. Inspecting Individual Commits

Provide commands to inspect the commit referenced by `origin/main`:

1. Including its metadata and patch.
2. Including a statistical summary of file changes.
3. Without displaying its patch.

??? success "Answer"

    ```bash
    git show origin/main
    git show --stat origin/main
    git show --no-patch origin/main
    ```

    The `--no-patch` option suppresses the patch while retaining commit information such as the hash, author, date and commit message.

    These commands inspect locally available Git objects.

### B.4. Comparing File Changes

Provide commands to:

1. Compare the file snapshots at the tips of `origin/main` and `main`.
2. Display cumulative changes on the local side since the merge base.
3. Display cumulative changes on the remote-tracking side since the merge base.

??? success "Answer"

    **Compare endpoint snapshots**

    ```bash
    git diff origin/main..main
    ```

    **Changes on the local side**

    ```bash
    git diff origin/main...main
    ```

    **Changes on the remote-tracking side**

    ```bash
    git diff main...origin/main
    ```

    Unlike three-dot commit selection, three-dot `git diff` is directional.

    It compares the merge base with the second reference.

## C. Output Interpretation

### C.1. Upstream Information

Consider the following output from `git branch -vv`:

```text
* main     a12bc34 [origin/main: behind 3] Update documentation
  develop  b56de78 [origin/develop: ahead 2] Add configuration
  feature  c90fa12 Add troubleshooting section
```

Determine:

1. Which branch is currently checked out?
2. Which branches have configured upstream references?
3. How does each branch relate to its upstream?
4. Can this output establish the current state of the remote repository?

??? success "Answer"

    - `main` is currently checked out, as indicated by `*`.
    - `main` tracks `origin/main` and is behind it by three commits.
    - `develop` tracks `origin/develop` and is ahead of it by two commits.
    - `feature` has no upstream relationship displayed.

    The abbreviated hashes identify the commits currently referenced by the local branches.

    The output reflects locally stored information.

    It cannot independently establish whether the actual remote branches have changed since the remote-tracking references were last updated.

### C.2. Interpreting Branch Divergence

Consider the following command:

```bash
git rev-list --left-right --count origin/main...main
```

Interpret each possible result:

| Output | Interpretation |
| --- | --- |
| `0 0` | ? |
| `0 4` | ? |
| `3 0` | ? |
| `3 4` | ? |

What would the last result become if the references were reversed?

??? success "Answer"

    | Output | Interpretation |
    | --- | --- |
    | `0 0` | Both references have identical reachable commit histories |
    | `0 4` | The local branch is ahead by four commits |
    | `3 0` | The local branch is behind by three commits |
    | `3 4` | The branches have diverged |

    For the final result:

    - Three commits are reachable exclusively from `origin/main`.
    - Four commits are reachable exclusively from `main`.

    Reversing the references:

    ```bash
    git rev-list --left-right --count main...origin/main
    ```

    would produce:

    ```text
    4    3
    ```

    The left and right counts correspond to the order of the references.

### C.3. Revision Range Analysis

Consider the following simplified commit graph:

```text
A---B---C---D       origin/main
         \
          E---F---G main
```

Assume that the letters represent individual commits.

Determine which commits are selected by each command:

1. `git log main..origin/main`
2. `git log origin/main..main`
3. `git log origin/main...main`
4. `git log main...origin/main`

Also determine the output of:

```bash
git rev-list --left-right --count origin/main...main
```

??? success "Answer"

    | Command | Selected commits |
    | --- | --- |
    | `git log main..origin/main` | D |
    | `git log origin/main..main` | E, F, G |
    | `git log origin/main...main` | D, E, F, G |
    | `git log main...origin/main` | D, E, F, G |

    Commits A, B and C are reachable from both references and are therefore excluded from these revision ranges.

    The divergence count is:

    ```text
    1    3
    ```

    The local branch contains three exclusive commits, while the remote-tracking branch contains one exclusive commit.

    The branches have diverged.

    The table describes commit membership rather than the precise order in which Git displays the commits.

### C.4. Interpreting Left-Right Markers

Consider the following command:

```bash
git log --left-right --oneline origin/main...main
```

Example output:

```text
> a12bc34 Update technical guide
< b56de78 Correct configuration
> c90fa12 Add knowledge check
< d34ef56 Update README
```

Which commits belong exclusively to each side?

What would the corresponding divergence count be?

??? success "Answer"

    The `<` marker identifies commits exclusive to the first reference, `origin/main`.

    The `>` marker identifies commits exclusive to the second reference, `main`.

    **Remote-tracking side**

    - b56de78
    - d34ef56

    **Local side**

    - a12bc34
    - c90fa12

    The corresponding divergence count is:

    ```text
    2    2
    ```

    Reversing the references would reverse the markers but would not change the selected set of commits.

### C.5. Revision Ranges in git diff

Consider the following commit graph:

```text
A---B---C---D       origin/main
         \
          E---F     main
```

Which commit snapshots are compared by the following commands?

1. `git diff origin/main..main`
2. `git diff origin/main...main`
3. `git diff main...origin/main`

??? success "Answer"

    Commit C is the merge base of the two branches.

    | Command | Compared snapshots |
    | --- | --- |
    | `git diff origin/main..main` | D and F |
    | `git diff origin/main...main` | C and F |
    | `git diff main...origin/main` | C and D |

    The first command compares the endpoint snapshots directly.

    The second displays the net changes on the local side since the merge base.

    The third displays the net changes on the remote-tracking side since the merge base.

    Unlike `git log`, `git diff` compares file snapshots rather than selecting sets of commits.

## D. Practical Application

### D.1. Verifying Synchronization After a Push

You have committed and pushed changes to GitHub.

Describe a verification procedure that establishes whether your local `main` branch and the actual remote `main` branch are synchronized.

??? success "Answer"

    **Inspect the local state and upstream relationship**

    ```bash
    git status
    git branch -vv
    ```

    **Refresh remote-tracking references**

    ```bash
    git fetch origin
    ```

    **Measure divergence**

    ```bash
    git rev-list --left-right --count origin/main...main
    ```

    Expected result:

    ```text
    0    0
    ```

    This establishes that `main` and the freshly updated `origin/main` reference identify the same commit.

    For additional verification, inspect the local commit and query the remote branch directly:

    ```bash
    git show --no-patch main
    git ls-remote --heads origin main
    ```

    The commit hashes should match.

    This establishes synchronization at the time of the verification. Subsequent changes to the remote branch remain possible.

    Uncommitted working tree changes are a separate issue and should be inspected using `git status`.

### D.2. Reviewing Incoming Changes

A colleague has published several commits to the remote `main` branch.

You want to inspect these changes without integrating them into your local branch.

Describe the appropriate workflow.

??? success "Answer"

    Refresh the remote-tracking references:

    ```bash
    git fetch origin
    ```

    List incoming commits:

    ```bash
    git log main..origin/main --oneline
    ```

    Inspect their individual patches:

    ```bash
    git log -p main..origin/main
    ```

    Inspect the cumulative changes on the remote-tracking side:

    ```bash
    git diff main...origin/main
    ```

    If necessary, visualize the branch histories:

    ```bash
    git log --oneline --graph --decorate --all
    ```

    These operations allow the incoming changes to be reviewed without merging or rebasing them into the local branch.

### D.3. Managing the Local Remote Default Branch

Assume that both `origin/main` and `origin/develop` exist locally.

Provide the commands required to:

1. Inspect the current target of `origin/HEAD`.
2. Manually set it to `origin/develop`.
3. Automatically restore it to the actual remote default branch.
4. Remove the local symbolic reference entirely.

Do any of these operations change the default branch on GitHub?

??? success "Answer"

    **Inspect the current target**

    ```bash
    git symbolic-ref refs/remotes/origin/HEAD
    ```

    **Manually change the target**

    ```bash
    git remote set-head origin develop
    ```

    **Automatically determine the remote default branch**

    ```bash
    git fetch origin
    git remote set-head origin --auto
    ```

    **Remove the local symbolic reference**

    ```bash
    git remote set-head origin --delete
    ```

    These operations manage the locally stored `origin/HEAD` symbolic reference.

    They do not change the default branch on GitHub or modify the commit history of any branch.

    The corresponding remote-tracking reference must exist locally when setting the target.

## E. Troubleshooting

### E.1. Remote-Tracking Reference Is Outdated

A colleague reports that a new commit has been pushed to GitHub.

However, `git show origin/main` still displays an older commit.

How would you establish whether the local remote-tracking reference is outdated and correct the problem?

??? success "Answer"

    **Diagnosis**

    Inspect the locally recorded commit:

    ```bash
    git show --no-patch origin/main
    ```

    Query the actual remote branch:

    ```bash
    git ls-remote --heads origin main
    ```

    Compare the commit hashes.

    If they differ, the remote-tracking reference does not reflect the remote branch's state at the time of the query.

    **Resolution**

    ```bash
    git fetch origin
    ```

    **Verification**

    ```bash
    git show --no-patch origin/main
    git ls-remote --heads origin main
    ```

    The hashes should now match, assuming the remote branch has not changed again and the conventional fetch configuration is in use.

    Fetching updates the remote-tracking reference without integrating the changes into the local `main` branch.

### E.2. Local and Remote Histories Have Diverged

After fetching, the following command:

```bash
git rev-list --left-right --count origin/main...main
```

produces:

```text
2    3
```

A normal push is rejected.

Describe how you would investigate the situation and explain the available integration strategies.

??? success "Answer"

    **Diagnosis**

    The remote-tracking branch contains two exclusive commits, while the local branch contains three exclusive commits.

    Inspect both sides:

    ```bash
    git log --left-right --oneline origin/main...main
    git log --oneline --graph --decorate --all
    ```

    Inspect the cumulative file changes:

    ```bash
    git diff origin/main...main
    git diff main...origin/main
    ```

    **Integration strategies**

    - Merge: integrate the two histories while preserving the existing commits, normally creating a merge commit in this divergent scenario.
    - Rebase: reapply the exclusive local commits on top of the updated upstream branch, rewriting the affected local commits.

    The appropriate strategy depends on the project's workflow and whether the local commits have already been shared.

    Inspect the working tree and resolve any conflicts before attempting to publish the integrated history.

    Do not force-push simply to eliminate divergence, as this may overwrite remote history.

    **Verification**

    After integration and a successful normal push:

    ```bash
    git fetch origin
    git rev-list --left-right --count origin/main...main
    ```

    The expected result is `0 0`, assuming no subsequent remote changes.

### E.3. Remote Default Branch Has Changed

The following command:

```bash
git symbolic-ref refs/remotes/origin/HEAD
```

produces:

```text
refs/remotes/origin/master
```

However:

```bash
git ls-remote --symref origin HEAD
```

produces:

```text
ref: refs/heads/main HEAD
a12bc3456789abcdef0123456789abcdef012345 HEAD
```

Explain the discrepancy and correct it.

??? success "Answer"

    **Diagnosis**

    The locally stored `origin/HEAD` symbolic reference still identifies `origin/master` as the remote default branch.

    The remote repository now identifies `main` as its default branch.

    **Resolution**

    Refresh the remote-tracking references and update the local symbolic reference:

    ```bash
    git fetch origin
    git remote set-head origin --auto
    ```

    **Verification**

    ```bash
    git symbolic-ref refs/remotes/origin/HEAD
    git branch -r
    ```

    The expected symbolic reference is:

    ```text
    refs/remotes/origin/main
    ```

    The remote-tracking branch listing should include:

    ```text
    origin/HEAD -> origin/main
    ```

    This operation does not rename any local branch or change the default branch on the remote repository.

### E.4. Deleted Remote Branch Still Appears Locally

A colleague deletes the remote `feature` branch.

However, running `git branch -r` still displays `origin/feature`.

Explain why this happens and remove the obsolete remote-tracking reference without deleting any corresponding local branch.

??? success "Answer"

    **Diagnosis**

    Remote-tracking references are maintained locally and may continue to exist after the corresponding remote branches have been deleted.

    Compare the local and remote listings:

    ```bash
    git branch -r
    git ls-remote --heads origin
    ```

    If `origin/feature` appears locally but the corresponding remote branch is absent, the remote-tracking reference is obsolete.

    **Resolution**

    ```bash
    git fetch --prune origin
    ```

    The `--prune` option removes obsolete remote-tracking references according to the configured refspecs.

    **Verification**

    ```bash
    git branch -r
    git branch
    ```

    The obsolete `origin/feature` reference should no longer appear.

    Under a conventional remote configuration, any corresponding local `feature` branch remains unaffected.
