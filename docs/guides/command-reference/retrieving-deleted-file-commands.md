# Command Reference

The examples below assume that commands are executed from the repository root. Replace `abc1234` with the relevant commit hash and `path/to/file.md` with the historical file path.

### B.1. Locating Historical Files

| Command | Purpose |
| --- | --- |
| `git log --all -- path/to/file.md` | Display commits affecting the specified path, starting from available refs and HEAD. |
| `git log --all --diff-filter=D -- path/to/file.md` | Identify commits reporting deletion of the specified path. |
| `git log --all --name-only --pretty=format:` | List filenames reported in historical commit changes without commit headers. |
| `git log --all --name-only --pretty=format: \| sort -u` | Sort historical filenames and remove duplicate lines. |
| `git log --all --name-only --pretty=format: \| sort -u \| grep -iF 'reference'` | Filter historical filenames using a case-insensitive literal search. |
| `git log --follow --name-status -- path/to/file.md` | Follow the history of a single file across detected renames. |
| `git ls-tree -r --name-only abc1234` | List file paths in the specified commit snapshot. |

`--all` searches history reachable from local refs and HEAD; it does not fetch remote history or guarantee access to unreachable commits. The filename search lists paths reported by commit diffs, rather than enumerating every historical snapshot.

### B.2. Inspecting Historical Content

| Command | Purpose |
| --- | --- |
| `git show abc1234:path/to/file.md` | Display the file contents stored in the specified commit. |
| `git show HEAD~5:path/to/file.md` | Display the file contents five first-parent steps before HEAD. |
| `git show abc1234^:path/to/file.md` | Display the file contents in the first parent of the specified commit. |
| `git show --name-status abc1234` | Display commit information and the status of changed paths. |
| `git show abc1234:path/to/file.md > /tmp/historical-file.md` | Write historical contents to a separate file without switching commits. |

The `git show` commands do not modify HEAD, the index or the working tree. Shell redirection writes to the specified destination and may overwrite it.

### B.3. Restoring Historical Files

| Command | Purpose |
| --- | --- |
| `git restore --source=abc1234 -- path/to/file.md` | Restore the file from the specified commit into the working tree. |
| `git restore --source=abc1234^ -- path/to/file.md` | Restore the file from the first parent of the specified commit. |
| `git status --short -- path/to/file.md` | Inspect the status of the restored file. |
| `git add -- path/to/file.md` | Stage the restored file. |
| `git diff --cached -- path/to/file.md` | Review the staged restoration. |

`git restore --source` does not stage changes by default. It may overwrite current working-tree content or remove a tracked path that is absent from the source snapshot.

### B.4. HEAD and Checkout Operations

| Command | Purpose |
| --- | --- |
| `git status` | Display the current branch or detached HEAD state and repository status. |
| `git branch --show-current` | Display the current branch name; output is empty when HEAD is detached. |
| `git log -1 --oneline` | Display the currently checked-out commit. |
| `git reflog -n 10` | Display recent HEAD movements, including checkout operations. |
| `git checkout HEAD~5` | Check out the commit five first-parent steps before HEAD in detached HEAD state. |
| `git switch --detach HEAD~5` | Explicitly enter detached HEAD state at the earlier commit. |
| `git switch main` | Switch to the main branch. |
| `git switch -` | Return to the previous checkout position. |
| `git switch -c recovery-branch` | Create and switch to a branch at the current commit. |

### B.5. Stash Operations and Conflict Diagnostics

| Command | Purpose |
| --- | --- |
| `git stash` | Temporarily store staged and unstaged tracked changes. |
| `git stash push -u` | Also include untracked files, but not ignored files. |
| `git stash list` | List available stash entries. |
| `git stash show -p 'stash@{0}'` | Display the tracked-file patch associated with the most recent stash. |
| `git stash apply 'stash@{0}'` | Apply the specified stash without removing it. |
| `git stash pop` | Apply the most recent stash and remove it if application succeeds. |
| `git diff --name-only --diff-filter=U` | List unmerged paths. |
| `git stash drop 'stash@{0}'` | Remove the specified stash entry. |
| `git reset --hard HEAD` | Reset the index and working tree to HEAD, discarding tracked changes. |

!!! warning
    Verify the selected stash and preserve any independent work before using `git stash drop` or `git reset --hard HEAD`. A hard reset can also remove untracked files that obstruct tracked paths. See the accompanying troubleshooting article for the recovery procedure.

### B.6. Final Verification

| Command | Purpose |
| --- | --- |
| `git status --short` | Display staged, unstaged and untracked paths. |
| `git diff` | Review unstaged changes to tracked files. |
| `git diff --cached` | Review staged changes relative to HEAD. |
| `git diff --check` | Check unstaged changes for whitespace errors and introduced conflict markers. |
| `git diff --cached --check` | Perform the same checks on staged changes. |

Ordinary `git diff` does not display untracked files. Use `git status` to identify them and inspect their contents separately.

This article accompanies the blog post [Retrieving Deleted Files from Git History](../../blog/posts/retrieving-deleted-file.md)

