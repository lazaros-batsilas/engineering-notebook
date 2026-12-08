# Troubleshooting and Diagnostics

### A.1. A Deleted File Cannot Be Located

If the original path is known, inspect its history and identify deletion commits:

```bash
git log --all -- path/to/file.md
git log --all --diff-filter=D -- path/to/file.md
```

If the path is unknown, search historical filenames:

```bash
git log --all --name-only --pretty=format: | sort -u | grep -iF 'reference'
```

If the file was renamed, inspect its history using a known historical or current path:

```bash
git log --follow --name-status -- path/to/file.md
```

`--follow` works with a single path and uses rename detection, which is not guaranteed to identify every rename. Git can only retrieve content that was recorded in its object database. A file that was never committed, staged or otherwise saved by Git may not be recoverable through Git.

### A.2. The File Does Not Exist in the Selected Commit

A deletion commit normally does not contain the deleted file. Inspect the changes introduced by the commit:

```bash
git show --name-status abc1234
```

For an ordinary deletion commit, inspect the file in its parent:

```bash
git show abc1234^:path/to/file.md
```

Replace `abc1234` with the actual commit hash. For a merge commit, inspect the relevant parent rather than assuming the first parent contains the file.

To list the files present in a historical snapshot:

```bash
git ls-tree -r --name-only abc1234^
```

Paths in `git show commit:path` are normally relative to the repository root. Check the spelling, capitalization and historical location of the file.

### A.3. Git Is in a Detached HEAD State

After checking out an earlier commit, Git may report a detached HEAD state.

```bash
git status
git branch --show-current
git log -1 --oneline
git reflog -n 10
```

An empty result from `git branch --show-current` indicates a detached HEAD in a repository with a checked-out commit. The reflog helps identify previous checkout operations.

If no changes or commits need to be preserved, return to the original branch:

```bash
git switch main
```

Alternatively, `git switch -` returns to the previous checkout position, provided that position is the intended destination.

If commits were created while HEAD was detached, preserve them by creating a branch before leaving:

```bash
git switch -c recovery-branch
```

Do not use `git checkout HEAD` to return to the original branch: HEAD already refers to the current commit.

### A.4. Applying a Stash Produces Merge Conflicts

A stash may conflict when applied to a different snapshot from the one in which it was created.

Inspect the current state:

```bash
git status
git stash list
git stash show -p 'stash@{0}'
git diff --name-only --diff-filter=U
```

A failed `git stash pop` due to conflicts normally retains the stash. Verify this before attempting recovery, and identify the correct stash entry rather than assuming it is always `stash@{0}`.

If the stash was applied to the wrong commit, first preserve any independent changes or conflict-resolution work that you want to keep. Only if the stash has been verified and all current tracked changes can safely be discarded, use:

```bash
git reset --hard HEAD
git switch main
git stash apply 'stash@{0}'
```

!!! warning
    `git reset --hard HEAD` discards staged and unstaged tracked changes and may remove untracked files that obstruct tracked paths. It is not a general-purpose stash undo command. Do not execute it until the necessary changes have been backed up and the stash has been verified.

If conflicts remain on the intended branch, resolve the conflicting files manually and stage the resolved files with `git add`.

Verify the recovered changes:

```bash
git status
git diff
git diff --cached
```

Only after confirming that the correct changes have been recovered, remove the corresponding stash entry:

```bash
git stash drop 'stash@{0}'
```

Using `git stash apply` instead of `git stash pop` retains the stash until it is explicitly removed.

### A.5. Restoring a Historical File Would Overwrite Current Changes

Before restoring a file, inspect its current state:

```bash
git status --short -- path/to/file.md
git diff -- path/to/file.md
git diff --cached -- path/to/file.md
```

If only the historical contents are required, inspect them without modifying the working tree:

```bash
git show abc1234:path/to/file.md
```

Alternatively, save the historical contents to a separate, unused path outside the repository:

```bash
git show abc1234:path/to/file.md > /tmp/historical-file.md
```

Shell redirection can overwrite an existing destination file, so choose an unused filename.

If restoring the original path is intentional, use:

```bash
git restore --source=abc1234 -- path/to/file.md
```

This modifies the working tree but does not stage the restored file by default.

### A.6. Verifying the Restored File

Inspect the repository state after restoring the file:

```bash
git status --short
git diff -- path/to/file.md
```

A file deleted in a previous commit may appear as untracked after restoration. Ordinary `git diff` does not display untracked file contents. Inspect the file directly before staging it.

If the restoration should become part of the repository history:

```bash
git add -- path/to/file.md
git diff --cached -- path/to/file.md
```

Commit the restoration only after verifying the staged changes.

This article accompanies the blog post [Retrieving Deleted Files from Git History](../../blog/posts/retrieving-deleted-file.md)
