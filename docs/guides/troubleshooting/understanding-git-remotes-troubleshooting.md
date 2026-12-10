## Troubleshooting and Diagnostics
### Git Remotes

### A.1. Remote-Tracking References Are Outdated

A colleague has pushed new commits to the remote repository, but `origin/main` does not appear to reflect these changes.

Inspect the locally stored remote-tracking references:

```bash
git branch -r
git show --no-patch origin/main
```

The first command lists all locally stored remote-tracking branches, among which `origin/main` should appear. The second command displays information about the commit currently referenced by `origin/main`, including its hash, author, date and commit message. The `--no-patch` option suppresses the actual file changes introduced by the commit, making the output more concise and readable.

Both commands operate on locally stored information without communicating with the remote repository.

If `git show` returns the same commit hash as that of the latest commit pushed by the colleague, we can conclude that `origin/main` is up to date, assuming no subsequent changes have been made to the remote branch.

To investigate further, query the references maintained by the remote repository:

```bash
git ls-remote --heads origin
```

Unlike the previous commands, `git ls-remote` communicates directly with the remote repository. The `--heads` option restricts the output to branch references, excluding tags and other references such as `HEAD`. Specifically, the command displays the commit hash and reference name associated with each remote branch.

To restrict the output to the remote `main` branch, run:

```bash
git ls-remote --heads origin main
```

If the commit hash associated with the remote `main` branch differs from that of `origin/main`, the locally stored remote-tracking reference does not reflect the current state of the remote branch.

To update the remote-tracking references, so that they point to the remote system:

```bash
git fetch origin
```

Verify the updated reference:

```bash
git show --no-patch origin/main
```

This should now display the hash of the colleague's latest pushed commit, assuming no subsequent changes have been made to the remote branch.

The key takeaway is that `origin/main` represents the last locally recorded state of the remote `main` branch, not necessarily its current state. By contrast, `git ls-remote` retrieves reference information directly from the remote repository without updating the local remote-tracking references. The `git fetch` command updates these references without integrating the retrieved changes into the local `main` branch.

### A.2. The Local Branch Is Behind the Remote Branch

After fetching, Git reports that the local branch is behind its upstream reference.

Inspect the upstream relationship:

```bash
git status
git branch -vv
git rev-list --left-right --count origin/main...main
```

In this scenario, `git status` reports that the current local branch is behind its upstream branch and specifies the number of commits by which it is behind.

The `git branch -vv` command, on the other hand, lists all local branches, together with their abbreviated commit hashes, commit messages and upstream relationships. Importantly, it indicates how many commits each local branch is ahead of or behind its configured upstream branch, where applicable.

Example output:

```text
* main     a12bc34 [origin/main: behind 3] docs: update guide
  develop  b56de78 [origin/develop] Add configuration
  feature  c90fa12 Add troubleshooting section
```

The divergence between two specific branches can be examined more succinctly using `git rev-list --left-right --count`, which outputs only the number of commits exclusive to each branch.

In our example, the expected output is:

```text
3    0
```

This indicates that three commits are reachable from `origin/main` but not from `main`, while the local branch contains no exclusive commits. The local branch is therefore three commits behind its remote-tracking counterpart.

To investigate further, inspect the incoming commits and their changes:

```bash
git log main..origin/main --oneline
git diff main...origin/main
```

The first command lists the commits reachable from `origin/main` but not from `main`. In our example, we should expect three commits.

The second command displays the cumulative file changes between the common ancestor (merge base) of the two branches and `origin/main`. Since the local branch is strictly behind its upstream branch in this scenario, this corresponds to the changes introduced by the three incoming commits.

Note that three dot notation for `git diff` has different semantics than for `git log` and `git rev-list`. 

If synchronization is desired, the incoming changes must be integrated into the local branch.

Note that fetching alone updates the remote-tracking references but does not integrate the retrieved changes into the local branch.


### A.3. Local and Remote Branch Histories Have Diverged

Both the local and remote branches contain commits that are not present in the other branch's history.

Refresh the remote-tracking references:

```bash
git fetch origin
```

Measure the divergence:

```bash
git rev-list --left-right --count origin/main...main
```

Example output:

```text
2    3
```

This indicates that the remote-tracking branch contains two exclusive commits, while the local branch contains three exclusive commits.

Inspect both sides of the divergence:

```bash
git log main..origin/main --oneline
git log origin/main..main --oneline
git log --left-right --oneline origin/main...main
```

The first command lists commits reachable exclusively from `origin/main` (two in our example), while the second lists commits reachable exclusively from `main` (three in our example).

The third command lists commits reachable from either branch but not from both (symmetric set difference). The `--left-right` option additionally identifies which side each commit belongs to: `<` denotes commits exclusive to `origin/main`, while `>` denotes commits exclusive to `main`.

The divergence can be visualized more clearly by displaying the commit history as a graph:

```bash
git log --oneline --graph --decorate --all
```

Inspect the cumulative file changes introduced independently on each side:

```bash
git diff origin/main...main
git diff main...origin/main
```

The first command displays the changes introduced on the local branch since the common ancestor (merge base), while the second displays the changes introduced on the remote-tracking branch since that same ancestor.

The branch histories must be reconciled before the local commits can be published through a normal push.

The two principal integration strategies are **merging** and **rebasing**:

- **Merge:** Integrates the two branch histories by creating a merge commit, preserving the existing commits and their history.
- **Rebase:** Reapplies the exclusive local commits on top of the updated upstream branch, producing a linear history but rewriting the affected local commits.

The appropriate integration strategy depends on the project's workflow and whether the affected commits have already been shared with other contributors.

!!! warning
    Do not force-push simply to eliminate divergence. Doing so may overwrite remote history and discard commits from other contributors.

### A.4. `origin/HEAD` Points to an Outdated Default Branch

The default branch of the remote repository has changed, but `origin/HEAD` still points to the previous default branch.

Typically, the default branch of a repository is named `main` or `master`, with `origin/HEAD` pointing to the corresponding remote-tracking reference (`origin/main` or `origin/master`).

Inspect both the locally stored symbolic reference and the actual default branch on the remote repository:

```bash
git symbolic-ref refs/remotes/origin/HEAD
git ls-remote --symref origin HEAD
```

The first command displays the target of the locally stored `origin/HEAD` symbolic reference, while the second queries the remote repository directly to determine its current default branch.

If the targets refer to different branches, refresh the remote-tracking references and update the local symbolic reference:

```bash
git fetch origin
git remote set-head origin --auto
```

The `--auto` option queries the remote repository to determine its default branch and updates `origin/HEAD` accordingly.

Verify the updated symbolic reference:

```bash
git branch -r
git symbolic-ref refs/remotes/origin/HEAD
```

Updating `origin/HEAD` modifies only the locally stored symbolic reference. It neither changes the default branch on the remote repository nor modifies the commit history of any branch.

### A.5. Deleted Remote Branches Still Appear Locally

A branch has been deleted from the remote repository but continues to appear when listing remote-tracking references.

Inspect the locally stored references:

```bash
git branch -r
```

Query the actual remote branches:

```bash
git ls-remote --heads origin
```

If a branch appears only in the local listing, its remote-tracking reference may be obsolete.

Fetch and prune obsolete references:

```bash
git fetch --prune origin
```

Verify the result:

```bash
git branch -r
```

Pruning removes obsolete remote-tracking references according to the configured refspecs. Under a conventional remote configuration, it does not delete the corresponding local branches.

This article accompanies the blog post [understanding Git Remotes](../../blog/posts/understanding-git-remotes.md)