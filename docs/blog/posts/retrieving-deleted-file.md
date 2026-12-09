---
date: 2026-12-08 18:00:00
categories:
  - Git
  - Learning Journey
---

# Retrieving Deleted Files from Git History

While refactoring the technical documentation of this website, I needed to retrieve the contents of a file that I had previously deleted.

My initial approach was to temporarily check out an earlier commit, inspect the file and then return to the current version of the repository. What seemed like a straightforward operation resulted in merge conflicts. Here is what happened and what I learned from the experience.

<!-- more -->

## The Original Problem

I executed the following sequence of commands:

```bash
git stash
git checkout HEAD~5
git checkout HEAD
git stash pop
```

My intention was to temporarily store my uncommitted changes, move five commits back in history, inspect the deleted file, return to the latest commit and restore my changes.

However, the third command did not behave as I expected. Instead of returning to the `main` branch, it left me at the earlier commit. In retrospect, the command was redundant in this context, as it instructed Git to check out the commit that was already checked out.

The final command attempted to apply the stashed changes to an earlier snapshot of the repository, resulting in merge conflicts.

## Understanding Detached HEAD

`HEAD` identifies the currently checked-out position in the repository. Under normal circumstances, it refers symbolically to a branch, which in turn points to a commit.

When executing:

```bash
git checkout HEAD~5
```

Git enters a state known as **detached HEAD**, in which `HEAD` points directly to a commit rather than to a branch.

Executing `git checkout HEAD` at this point simply checks out the commit that is already checked out.

The correct sequence, assuming I was originally on the `main` branch, would have been:

```bash
git stash
git checkout HEAD~5
git switch main
git stash pop
```

Alternatively, `git switch -` could have been used instead of `git switch main` to return to the previously checked-out branch.

## A Better Approach to Retrieving Deleted Files

Although the corrected sequence would have achieved the intended result, the entire process was unnecessarily complicated.

Git provides commands for inspecting and retrieving historical files without switching branches or checking out an entire historical snapshot.

### Locating a Deleted File

If the original path of the file is known, the following command displays its commit history across all available refs:

```bash
git log --all -- path/to/file.md
```

To specifically identify commits in which the file was deleted, we can use:

```bash
git log --all --diff-filter=D -- path/to/file.md
```

If the original path is unknown, we can search through historical filenames:

```bash
git log --all --name-only --pretty=format: | sort -u
```

The output can be further filtered using `grep` to narrow down the search.

### Inspecting a Historical File

Once a suitable commit has been identified, the contents of the file can be displayed using:

```bash
git show <commit>:path/to/file.md
```

If the identified commit is the one that deleted the file, we can typically inspect its parent instead:

```bash
git show <commit>^:path/to/file.md
```

Neither command modifies the working tree, the staging area or `HEAD`.

### Restoring a Historical File

If we want to restore the file rather than simply inspect its contents, we can use:

```bash
git restore --source=<commit> -- path/to/file.md
```

This restores the specified file to the working tree without switching branches or checking out the entire historical snapshot.

Care should be taken if the file already exists in the working tree, as its current contents may be overwritten.

## What I Learned

- `HEAD` refers to the currently checked-out position, not necessarily to the latest commit of a branch.
- Checking out a specific commit can result in a detached HEAD state.
- A stash should normally be reapplied in the context in which it was created to minimize the risk of conflicts.
- Git provides mechanisms for inspecting historical files without modifying the working tree, the staging area or `HEAD`.
- Individual files can be restored from earlier commits without switching branches.

The most important lesson was the distinction between inspecting the history of a repository and actually checking out a historical snapshot. Understanding this distinction allows for simpler, more targeted and safer Git operations.

The diagram below illustrates how different Git commands can be used depending on the intended operation.

![Choosing the appropriate Git operation for historical file retrieval](../../images/git-historical-file-recovery.svg)

## Supplementary Documentation

- [Retrieving Deleted Files from Git History – Troubleshooting](../../guides/troubleshooting/retrieving-deleted-files-from-git-history-troubleshooting.md)
- [Retrieving Deleted Files from Git History – Command Reference](../../guides/command-reference/retrieving-deleted-files-from-git-history-commands.md)
- [Retrieving Deleted Files from Git History – Knowledge Check](../../knowledge-checks/retrieving-deleted-files-from-git-history-knowledge-check.md)