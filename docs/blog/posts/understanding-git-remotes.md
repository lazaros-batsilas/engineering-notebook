---
date: 2026-11-29
categories:
  - Git
  - Development Environment
---

# Understanding Git Remotes Beyond Push and Pull

Verifying that the remote branch has been successfully updated is a useful step in the development process. This gave me an opportunity to better understand how remote repositories and remote-tracking branches work.

<!-- more -->

## Understanding the Local and the Remote

One of the most important insights is that both `origin` and `origin/main` are local constructs, despite their names suggesting otherwise.

The distinction between them is fundamental:

- `origin` is a named configuration identifying a remote repository.
- `origin/main` is a remote-tracking reference representing the last locally recorded state of the remote `main` branch.
- `origin/HEAD` is a symbolic reference identifying the locally recorded default branch of the remote repository.
- `main` is my local branch.

Unlike a branch, `origin` does not point to a commit or track version history. It contains configuration that enables Git to communicate with a remote repository. Both `origin/main` and `main`, on the other hand, are references that point to commits.

Since `origin/main` is a local construct, there must be a mechanism for updating it with information from the remote repository. This is accomplished using git fetch:

```bash
git fetch origin
```

This updates the relevant remote-tracking references without modifying my local `main` branch or integrating the fetched changes.

`origin/HEAD` is not a branch either. It is a symbolic reference pointing to another reference.

For example:

```text
origin/HEAD -> origin/main
```

This indicates that `main` is the locally recorded default branch of the remote repository.

Although `origin/HEAD` is not fixed, its target rarely changes during the lifetime of a typical project. In most conventional Git repositories, it points to either `origin/main` or `origin/master`. Its target may change when the default branch of the remote repository is renamed or when the project adopts a different branching strategy.

## Comparing Local and Remote Branch Histories

The following commands allow me to examine incoming and outgoing commits, as well as branch divergence:

```bash
git log main..origin/main --oneline
git log origin/main..main --oneline
git log main...origin/main --oneline
```

The two-dot notation between two references, `A..B`, is essentially a set difference operator. It selects commits that are reachable from B but not from A.

The three-dot notation represents the symmetric difference between the sets of commits reachable from A and B. It selects commits that are reachable from either reference but not from both.

Reversing the references to `B...A` selects the same set of commits.

Note that the two-dot and three-dot notations have different semantics when used with git diff. Specifically, the two-dot notation compares the file snapshots at the tips of the two branches, whereas the three-dot notation compares the file snapshot at their common ancestor (merge base) with that at the tip of the second branch.

Since `origin/main`, unlike the remote configuration `origin`, points to a commit, I can inspect that commit directly using:

```bash
git show origin/main
```

Finally, another useful command is:

```bash
git rev-list --left-right --count origin/main...main
```

This returns two numbers: a left count and a right count.

The left count represents the number of commits reachable from `origin/main` but not from `main`. The reverse is true for the right count.

A result of `0 0` means that the local branch and its remote-tracking reference are synchronized. Provided that the remote-tracking reference has just been updated, this also indicates synchronization with the remote branch at the time of the fetch.

Positive values for both counts suggest that the branches have diverged.

Note that the three-dot notation, rather than the two-dot notation, is used to examine both sides of the divergence.

## What I Have Learnt

This exercise has provided several useful insights:

- Remote-related Git constructs such as `origin`, `origin/main` and `origin/HEAD` exist locally.
- Remote-tracking references can be updated using `git fetch`.
- `origin` identifies a remote repository, whereas `origin/main` points to a commit.
- `origin/HEAD` is a symbolic reference identifying the locally recorded default branch of the remote repository. Unlike remote-tracking branch references, its target rarely changes.
- The two-dot notation in commit selection represents the set difference between the commits reachable from two references.
- The three-dot notation in commit selection represents the symmetric difference between those sets of commits.
- The `git rev-list --left-right --count A...B` command outputs two numbers. The left count corresponds to `B..A`, whereas the right count corresponds to `A..B`.


Interpreting revision ranges as mathematical set operations can help develop a clearer mental model of how Git compares branch histories.

## Supplementary Documentation

- [Git Remotes - Technical Guide](../../guides/understanding-git-remotes-guide.md)
- [Git Remotes - Troubleshooting](../../guides/troubleshooting/understanding-git-remotes-troubleshooting.md)
- [Git Remotes - Command Reference](../../guides/command-reference/understanding-git-remotes-commands.md)
- [Git Remotes - Knowledge Check](../../knowledge-checks/understanding-git-remotes-knowledge-check.md)
