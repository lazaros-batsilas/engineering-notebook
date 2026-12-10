# Git Remotes

## 1. Remote and Branch Inspection

### Fundamental constructs

| Construct | Description |
|---|---|
| `HEAD` | Normally identifies the currently checked-out local branch |
| `main` | Local branch pointing to a commit |
| `origin` | Named configuration identifying a remote repository |
| `origin/main` | Locally recorded state of the remote `main` branch |
| `origin/HEAD` | Symbolic reference identifying the locally recorded remote default branch |

### Inspecting remotes and branches

| Command | Description |
|---|---|
| `git remote` | Lists configured remotes |
| `git remote -v` | Displays fetch and push URLs |
| `git branch` | Lists local branches |
| `git branch -v` | Includes commit hashes and subjects |
| `git branch -vv` | Additionally displays upstream relationships |
| `git branch -r` | Lists remote-tracking references |
| `git branch -a` | Lists local branches and remote-tracking references |
| `git status` | Displays working tree and upstream tracking status |

All these commands retrieve locally stored information without contacting the remote repository.

### Remote configuration

```bash
git remote -v
```

Example output:

```text
origin  git@github.com:username/repository.git (fetch)
origin  git@github.com:username/repository.git (push)
```

The configuration of `origin` can also be inspected directly:

```bash
git config --local --get-regexp '^remote\.origin\.'
```

### Upstream relationships

```bash
git branch -vv
```

Example output:

```text
* main 037b784 [origin/main] docs: configure MkDocs Material
```

| Component | Meaning |
|---|---|
| `*` | Currently checked-out branch |
| `main` | Local branch |
| `037b784` | Abbreviated commit hash |
| `[origin/main]` | Configured upstream reference |
| Remaining text | Commit subject |

The upstream relationship enables Git to calculate whether the local branch is ahead of or behind its upstream reference.

## 2. Updating Remote-Tracking References

```bash
git fetch origin
```

Under a conventional remote configuration, this command downloads the required Git objects and updates the corresponding remote-tracking references without integrating changes into the local branch.

| Command | Description |
|---|---|
| `git fetch origin` | Fetches changes from `origin` |
| `git fetch --all` | Fetches from configured remotes, unless excluded |
| `git fetch --prune origin` | Fetches and removes obsolete remote-tracking references |
| `git ls-remote origin` | Queries references directly from the remote repository |
| `git ls-remote --heads origin` | Queries actual remote branch references |

The distinction between `git branch -r` and `git ls-remote --heads origin` is particularly important: the former displays locally stored information, whereas the latter queries the remote repository directly.

## 3. Inspecting and Managing origin/HEAD

```bash
git branch -r
```

Example output:

```text
origin/HEAD -> origin/main
origin/main
origin/develop
```

`origin/HEAD` is a symbolic reference pointing to the locally recorded default branch of the remote repository. Its target rarely changes but may become outdated if the remote default branch changes.

| Command | Description |
|---|---|
| `git symbolic-ref refs/remotes/origin/HEAD` | Inspects the local symbolic reference |
| `git ls-remote --symref origin HEAD` | Queries the actual remote default branch |
| `git remote set-head origin --auto` | Updates the local symbolic reference automatically |
| `git remote set-head origin main` | Manually sets the target to `origin/main` |
| `git remote set-head origin --delete` | Removes the local symbolic reference |

To synchronize an outdated `origin/HEAD`:

```bash
git fetch origin
git remote set-head origin --auto
```

The target remote-tracking reference must exist locally. These commands do not change the default branch on the remote server.

## 4. Comparing Branch Histories

### Two-dot and three-dot notation

For commit-selection commands such as `git log` and `git rev-list`:

| Notation | Selected commits |
|---|---|
| `A..B` | Commits reachable from B but not A |
| `B..A` | Commits reachable from A but not B |
| `A...B` | Commits reachable from either A or B, but not both |

### Inspecting incoming and outgoing commits

```bash
# Incoming commits
git log main..origin/main --oneline

# Outgoing commits
git log origin/main..main --oneline

# Exclusive commits on both sides
git log main...origin/main --oneline

# Distinguish the two sides
git log --left-right --oneline origin/main...main
```

The `--left-right` option identifies commits belonging exclusively to the left or right side using `<` and `>` markers, respectively.

To visualize the branch histories:

```bash
git log --oneline --graph --decorate --all
```

### Inspecting individual commits

```bash
git show origin/main
```

This displays the commit currently referenced by `origin/main`, including its metadata and normally its patch.

| Command | Description |
|---|---|
| `git show origin/main` | Inspects the commit |
| `git show --stat origin/main` | Displays a summary of changed files |
| `git show --no-patch origin/main` | Displays commit information without the patch |
| `git log -p main..origin/main` | Displays incoming commits and their patches |

### Measuring branch divergence

```bash
git rev-list --left-right --count origin/main...main
```

Example output:

```text
2    3
```

The local branch is behind by two commits and ahead by three commits.

| Output | Interpretation |
|---|---|
| `0 0` | Local and remote-tracking histories are synchronized |
| `0 3` | Local branch is ahead by three commits |
| `2 0` | Local branch is behind by two commits |
| `2 3` | Branch histories have diverged |

For the general expression:

```bash
git rev-list --left-right --count A...B
```

- Left count: number of commits in `B..A`.
- Right count: number of commits in `A..B`.

### Comparing file changes

The meaning of revision notation depends on the Git command being used.

| Notation | `git log` / `git rev-list` | `git diff` |
|---|---|---|
| `A..B` | Set difference | Compares endpoint snapshots |
| `A...B` | Symmetric difference | Compares the merge base with B |

Examples:

```bash
# Compare branch snapshots
git diff origin/main..main

# Inspect changes on the local side since the merge base
git diff origin/main...main

# Inspect changes on the remote side since the merge base
git diff main...origin/main
```

Unlike three-dot commit selection, three-dot `git diff` is directional.

## 5. Synchronization Checklist

Use the following commands to verify synchronization after publishing local commits:

```bash
# Inspect local state and upstream relationship
git status
git branch -vv

# Refresh remote-tracking references
git fetch origin

# Measure divergence
git rev-list --left-right --count origin/main...main
```

Expected result:

```text
0    0
```

This confirms that the local branch and its freshly updated remote-tracking reference point to the same commit. It reflects the state of the remote branch at the time of the fetch.

## Supplementary Documentation

This article accompanies the blog post [Understanding git Remotes.](../blog/posts/understanding-git-remotes.md)

- [Troubleshooting and Diagnostics](troubleshooting/understanding-git-remotes-troubleshooting.md)
- [Command Reference](command-reference/understanding-git-remotes-commands.md)
- [Knowledge Check](../knowledge-checks/understanding-git-remotes-knowledge-check.md)



