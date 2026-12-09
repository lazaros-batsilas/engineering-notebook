---
description: Assess your understanding of Git history, detached HEAD, stash operations, historical file inspection and safe file restoration.
---

# Retrieving Deleted Files from Git History – Knowledge Check

This knowledge check accompanies the blog post [Retrieving Deleted Files from Git History](../blog/posts/retrieving-deleted-file.md).


## A. Conceptual Understanding

### A.1. Historical Snapshots and Deleted Files

Why can Git retrieve a file that no longer exists in the current working tree?

Can Git necessarily recover a file that was never committed?

??? success "Answer"

    Git commits represent snapshots of the repository.

    Deleting a file and committing the deletion creates a new snapshot in which the file is absent.

    Earlier commits may still contain the original file.

    Consequently, the contents of the file can be retrieved from an appropriate historical commit.

    A file that was never committed may still be recoverable if its contents were recorded in Git's object database through another operation, such as staging or stashing.

    However, Git cannot guarantee recovery of content that it has never recorded.

### A.2. Attached and Detached HEAD

What is the difference between an attached HEAD and a detached HEAD?

Does entering a detached HEAD state modify the commit history?

??? success "Answer"

    In an attached HEAD state, HEAD refers symbolically to a branch, which in turn points to a commit.

    In a detached HEAD state, HEAD points directly to a commit rather than to a branch.

    For example:

    ```bash
    git checkout HEAD~5
    ```

    This checks out an earlier commit and enters a detached HEAD state.

    Entering this state does not itself modify existing commit history.

    However, new commits created while HEAD is detached do not automatically advance an existing branch.

    Such commits should be preserved by creating a branch if they are intended to remain accessible.

### A.3. Inspecting, Checking Out and Restoring

Explain the differences between the following commands:

```bash
git show abc1234:example.md
git checkout abc1234
git restore --source=abc1234 -- example.md
```

??? success "Answer"

    | Command | HEAD | Working tree | Staging area |
    | --- | --- | --- | --- |
    | `git show abc1234:example.md` | Unchanged | Unchanged | Unchanged |
    | `git checkout abc1234` | Moves to the specified commit | Updates to reflect the selected snapshot, subject to local changes | Updated as required |
    | `git restore --source=abc1234 -- example.md` | Unchanged | Restores the specified file | Unchanged by default |

    The first command displays historical file contents.

    The second checks out an entire historical snapshot and normally enters detached HEAD when given a commit hash.

    The third restores an individual file without switching branches.

    If only the historical contents are required, git show is the simplest and least disruptive approach.

### A.4. Stash Application and Repository Context

Why might applying a stash to an earlier commit produce merge conflicts?

What is the difference between `git stash apply` and `git stash pop`?

??? success "Answer"

    A stash records changes relative to the repository state in which it was created.

    Applying those changes to a different snapshot may introduce conflicts if the affected files have changed, moved or been deleted.

    A stash can be applied to another commit or branch, but successful application is not guaranteed.

    The two commands differ in their treatment of the stash entry:

    - `git stash apply` applies the changes while retaining the stash.
    - `git stash pop` applies the changes and removes the stash entry if application succeeds.

    If git stash pop encounters merge conflicts, the stash entry is normally retained.

    Using git stash apply can be preferable when the recovered changes must be verified before removing the stash.

## B. Command Knowledge

### B.1. Locating Historical Files

Provide commands to:

1. Inspect the history of a file whose original path is known.
2. Identify commits in which that file was deleted.
3. Follow the history of a file across detected renames.

Use `docs/guides/example.md` as the file path.

??? success "Answer"

    ```bash
    git log --all -- docs/guides/example.md

    git log --all --diff-filter=D -- docs/guides/example.md

    git log --follow --name-status -- docs/guides/example.md
    ```

    The `--all` option includes history reachable from available local refs and HEAD.

    It does not fetch additional history from remote repositories or guarantee access to unreachable commits.

    The `--diff-filter=D` option selects deletion changes.

    The `--follow` option follows the history of a single file across detected renames.

    Rename detection is heuristic and may not identify every historical rename.

### B.2. Searching for an Unknown Historical Path

A deleted file contained the word `reference` in its filename, but you cannot remember its original location.

Provide a command that searches historical filenames, removes duplicate lines and ignores capitalization.

??? success "Answer"

    ```bash
    git log --all --name-only --pretty=format: | sort -u | grep -iF 'reference'
    ```

    The pipeline consists of three operations:

    | Component | Purpose |
    | --- | --- |
    | `git log --all --name-only --pretty=format:` | Display filenames reported in historical commit changes without ordinary commit headers |
    | `sort -u` | Sort the output and remove duplicate lines |
    | `grep -iF 'reference'` | Perform a case-insensitive literal search |

    The command searches paths reported by historical commit diffs.

    It does not enumerate every file in every historical snapshot.

### B.3. Inspecting Historical Snapshots

Provide commands to:

1. List all file paths contained in commit `abc1234`.
2. Display the contents of `docs/guides/example.md` in that commit.
3. Display the contents of the same file five first-parent steps before HEAD.

??? success "Answer"

    ```bash
    git ls-tree -r --name-only abc1234

    git show abc1234:docs/guides/example.md

    git show HEAD~5:docs/guides/example.md
    ```

    The `git ls-tree` command inspects the tree associated with a commit.

    The `-r` option recursively traverses the tree.

    The `--name-only` option displays file paths without additional object information.

    The `commit:path` syntax identifies a particular file within a historical snapshot.

    Paths in these examples are relative to the repository root.

    None of these commands changes HEAD, the staging area or the working tree.

## C. Output Interpretation

### C.1. Understanding a Deletion Commit

Consider the following output:

```text
commit d4e5f67

    docs: remove redundant technical reference

D       docs/guides/example-reference.md
M       mkdocs.yml
```

The output was generated using:

```bash
git show --name-status d4e5f67
```

Explain the meaning of `D` and `M`.

Assuming this is an ordinary non-merge commit, provide a command to display the deleted file.

??? success "Answer"

    The status indicators describe changes introduced by the commit.

    - `D`: The specified file was deleted.
    - `M`: The specified file was modified.

    The deletion commit normally does not contain the deleted file.

    Its parent, however, should contain the file immediately before deletion.

    Retrieve its contents using:

    ```bash
    git show d4e5f67^:docs/guides/example-reference.md
    ```

    The `^` suffix identifies the first parent of the specified commit.

    For merge commits, inspect the relevant parent rather than automatically assuming that the first parent contains the desired file.

### C.2. Understanding HEAD Movements

Consider the following commit history:

```text
A --- B --- C --- D --- E
                        ^
                     main, HEAD
```

The following commands are executed:

```bash
git checkout HEAD~2
git checkout HEAD
```

Where do HEAD and `main` point after each command?

Which command would return HEAD to the main branch?

??? success "Answer"

    After the first command:

    ```text
    A --- B --- C --- D --- E
                ^           ^
               HEAD        main
    ```

    HEAD points directly to commit C.

    The main branch still points to commit E.

    After the second command, the state remains unchanged.

    HEAD already identifies commit C, so git checkout HEAD does not return to the main branch.

    To return to main:

    ```bash
    git switch main
    ```

    The resulting state is:

    ```text
    A --- B --- C --- D --- E
                            ^
                         main, HEAD
    ```

    HEAD is once again attached to the main branch.

### C.3. Interpreting a Restored File's Status

A file was deleted in a previous commit.

After executing:

```bash
git restore --source=abc1234 -- docs/guides/example.md
```

the following output appears:

```text
?? docs/guides/example.md
```

What does this output mean?

Why might an ordinary `git diff` produce no output?

??? success "Answer"

    The `??` status indicates that the restored file is untracked.

    The file exists in the working tree but is not present in the current staging area.

    The git restore command modifies the working tree by default without staging the restored file.

    Ordinary git diff does not display the contents of untracked files.

    Inspect the restored file directly.

    If the restoration is intentional, stage it:

    ```bash
    git add -- docs/guides/example.md
    ```

    Review the staged restoration:

    ```bash
    git diff --cached -- docs/guides/example.md
    ```

## D. Practical Application

### D.1. Retrieving Historical Content Without Modifying the Repository

You need to inspect a technical reference that was deleted several commits ago.

Your working tree contains important uncommitted changes.

The original file path is:

```text
docs/guides/python-reference.md
```

Retrieve the historical contents without stashing changes, switching branches or modifying the working tree.

??? success "Answer"

    Identify the deletion commit:

    ```bash
    git log --all --diff-filter=D -- docs/guides/python-reference.md
    ```

    Assume that the relevant deletion commit is `abc1234` and that it is an ordinary non-merge commit.

    Inspect the historical contents:

    ```bash
    git show abc1234^:docs/guides/python-reference.md
    ```

    If a separate copy is required, choose an unused destination outside the repository:

    ```bash
    git show abc1234^:docs/guides/python-reference.md > /tmp/python-reference-recovered.md
    ```

    Shell redirection writes to the specified destination and may overwrite an existing file.

    Therefore, verify that the destination is safe before executing the command.

    The git show operation does not modify HEAD, the staging area or the repository working tree.

    There is no need to stash existing changes.

### D.2. Restoring a Deleted File

A file was deleted in commit `abc1234`.

You want to restore the file to its original location and record the restoration in a new commit.

Assume that `abc1234` is an ordinary non-merge commit.

Provide a safe sequence of commands.

??? success "Answer"

    First, inspect the current repository state:

    ```bash
    git status --short
    ```

    Verify that the file exists in the parent of the deletion commit:

    ```bash
    git show abc1234^:docs/guides/example.md
    ```

    Confirm that restoring the file will not overwrite important current content.

    Restore the historical file:

    ```bash
    git restore --source=abc1234^ -- docs/guides/example.md
    ```

    Inspect the restored file and verify its status:

    ```bash
    git status --short -- docs/guides/example.md
    ```

    Stage the restored file:

    ```bash
    git add -- docs/guides/example.md
    ```

    Review all staged changes:

    ```bash
    git diff --cached
    ```

    Ensure that no unrelated changes will be included in the commit.

    Record the restoration:

    ```bash
    git commit -m "docs: restore historical technical guide"
    ```

    Verify the resulting state:

    ```bash
    git status
    git log -1 --oneline
    ```

    This procedure creates a new commit containing the restored file.

    It does not rewrite existing commit history or reverse unrelated changes introduced by the deletion commit.

### D.3. Preserving Commits Created in Detached HEAD

While inspecting an earlier commit, you accidentally make two new commits in detached HEAD state.

You want to preserve those commits before returning to the main branch.

How would you proceed?

??? success "Answer"

    Inspect the current state:

    ```bash
    git status
    git log -3 --oneline
    ```

    Create a branch at the current commit:

    ```bash
    git switch -c recovery-branch
    ```

    The new branch points to the most recent commit created while HEAD was detached.

    Earlier commits remain reachable through its history.

    Verify the branch:

    ```bash
    git branch -vv
    git log -3 --oneline
    ```

    Return to main:

    ```bash
    git switch main
    ```

    The recovered commits remain accessible through `recovery-branch`.

    Creating the recovery branch does not automatically integrate its commits into main.

    Integration, if required, is a separate operation.

## E. Troubleshooting

### E.1. A Stash Is Applied to the Wrong Commit

Consider the following sequence:

```bash
git stash
git checkout HEAD~5
git checkout HEAD
git stash pop
```

The final command produces merge conflicts.

Explain the cause and describe a safe recovery procedure.

??? success "Answer"

    The checkout of HEAD~5 enters detached HEAD state at an earlier commit.

    The subsequent git checkout HEAD does not return to the original branch.

    Consequently, the stash is applied to an earlier repository snapshot.

    This can produce conflicts because the stashed changes were created in a different repository context.

    **Diagnosis**

    ```bash
    git status
    git reflog -n 10
    git stash list
    git diff --name-only --diff-filter=U
    ```

    Identify the original branch and the relevant stash entry.

    Inspect the stash:

    ```bash
    git stash show -p 'stash@{0}'
    ```

    Replace the stash reference if a different entry is relevant.

    A conflicting git stash pop normally retains the stash, but this must be verified.

    **Recovery**

    Preserve any independent changes or conflict-resolution work that must not be lost.

    Only after verifying the stash, backing up necessary content and confirming that all current tracked changes can safely be discarded may the following recovery procedure be used:

    ```bash
    git reset --hard HEAD
    git switch main
    git stash apply 'stash@{0}'
    ```

    !!! warning
        Git reset --hard HEAD discards staged and unstaged tracked changes and may remove obstructing untracked files.

        It is not a general-purpose stash undo command.

    Resolve any remaining conflicts on the intended branch.

    **Verification**

    ```bash
    git status
    git diff
    git diff --cached
    ```

    Remove the corresponding stash entry only after confirming that the intended changes have been recovered.

    The entire problem could have been avoided by using git show to inspect the historical file directly.

### E.2. A Historical File Cannot Be Retrieved

The following command fails:

```bash
git show abc1234:docs/guides/example.md
```

Git reports that the path does not exist in the specified commit.

What could explain this problem?

How would you investigate it?

??? success "Answer"

    Possible causes include:

    - The selected commit deleted the file.
    - The file had not yet been created.
    - The file had a different historical name or location.
    - The path contains a spelling or capitalization error.

    Inspect the changes introduced by the selected commit:

    ```bash
    git show --name-status abc1234
    ```

    List the files contained in the selected snapshot:

    ```bash
    git ls-tree -r --name-only abc1234
    ```

    If the selected commit deleted the file, inspect its parent:

    ```bash
    git ls-tree -r --name-only abc1234^
    ```

    Search the file's history:

    ```bash
    git log --all -- docs/guides/example.md
    ```

    If a rename is suspected:

    ```bash
    git log --follow --name-status -- docs/guides/example.md
    ```

    Once the correct commit and historical path have been identified, repeat the git show command.

    The existence of a commit does not establish that a particular file exists within its snapshot.

### E.3. Restoration Would Overwrite Current Content

You want to retrieve an earlier version of a file that still exists in the current working tree.

The current version contains uncommitted changes.

Why might the following command be inappropriate?

```bash
git restore --source=abc1234 -- docs/guides/example.md
```

Provide a safer alternative.

??? success "Answer"

    The git restore command replaces the working-tree version of the specified file with the version stored in the selected commit.

    Consequently, important unstaged changes may be overwritten.

    Inspect the current state:

    ```bash
    git status --short -- docs/guides/example.md
    git diff -- docs/guides/example.md
    git diff --cached -- docs/guides/example.md
    ```

    If only the historical contents are required, use:

    ```bash
    git show abc1234:docs/guides/example.md
    ```

    Alternatively, save the historical version to a separate, unused destination:

    ```bash
    git show abc1234:docs/guides/example.md > /tmp/example-historical.md
    ```

    Compare the historical version with the current working-tree file:

    ```bash
    diff -u /tmp/example-historical.md docs/guides/example.md
    ```

    This allows the historical content to be examined without overwriting the current file.

    Restore the original path only when replacing its contents is intentional and the necessary current changes have been preserved.
