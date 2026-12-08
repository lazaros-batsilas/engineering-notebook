## Comprehensive Command Reference
### Git Remotes

### B.1. Remote and Branch Inspection

| Command | Description |
| --- | --- |
| `git remote` | List the configured remote names. |
| `git remote -v` | Display configured remote names and their fetch and push URLs. |
| `git branch` | List local branches and identify the currently checked-out branch. |
| `git branch -v` | List local branches with their abbreviated commit hashes and commit subjects. |
| `git branch -vv` | Additionally display upstream relationships and tracking information. |
| `git branch -r` | List locally stored remote-tracking references. |
| `git branch -a` | List both local branches and remote-tracking references. |
| `git status` | Display the working tree, staging area and upstream tracking status. |

### B.2. Remote Configuration

| Command | Description |
| --- | --- |
| `git config --local --get-regexp '^remote\.origin\.'` | Display repository-specific configuration entries associated with the remote named `origin`. |

### B.3. Updating Remote-Tracking References

| Command | Description |
| --- | --- |
| `git fetch origin` | Fetch objects and update the corresponding remote-tracking references without integrating changes into the local branch. |
| `git fetch --all` | Fetch from all configured remotes, unless explicitly excluded. |
| `git fetch --prune origin` | Fetch from `origin` and remove obsolete remote-tracking references according to the configured refspecs. |

### B.4. Querying the Remote Repository

| Command | Description |
| --- | --- |
| `git ls-remote origin` | Query references directly from the remote repository. |
| `git ls-remote --heads origin` | Query branch references directly from the remote repository. |
| `git ls-remote --symref origin HEAD` | Identify the symbolic target of HEAD on the remote repository. |

### B.5. Inspecting and Managing origin/HEAD

| Command | Description |
| --- | --- |
| `git symbolic-ref refs/remotes/origin/HEAD` | Display the target of the locally stored symbolic reference `origin/HEAD`. |
| `git remote set-head origin --auto` | Query the remote default branch and update `origin/HEAD` accordingly. |
| `git remote set-head origin main` | Manually set `origin/HEAD` to point to `origin/main`. |
| `git remote set-head origin --delete` | Remove the local symbolic reference `origin/HEAD`. |

### B.6. Comparing Branch Histories

| Command | Description |
| --- | --- |
| `git log main..origin/main --oneline` | Display commits reachable from `origin/main` but not from `main` (incoming commits). |
| `git log origin/main..main --oneline` | Display commits reachable from `main` but not from `origin/main` (outgoing commits). |
| `git log main...origin/main --oneline` | Display commits reachable from either reference but not from both. |
| `git log --left-right --oneline origin/main...main` | Display exclusive commits from both sides, distinguishing them with left and right markers. |
| `git log --oneline --graph --decorate --all` | Visualize commit histories, branch relationships and reference names. |
| `git rev-list --left-right --count origin/main...main` | Count commits exclusive to `origin/main` and `main`, respectively. |

### B.7. Inspecting Commits

| Command | Description |
| --- | --- |
| `git show origin/main` | Display the commit referenced by `origin/main`, including its metadata and normally its patch. |
| `git show --stat origin/main` | Display commit information and a statistical summary of file changes. |
| `git show --no-patch origin/main` | Display commit information without its patch. |
| `git log -p main..origin/main` | Display incoming commits together with their patches. |

### B.8. Comparing File Changes

| Command | Description |
| --- | --- |
| `git diff origin/main..main` | Compare the snapshots referenced by `origin/main` and `main`. |
| `git diff origin/main...main` | Compare the merge base with `main`, showing changes on the local side. |
| `git diff main...origin/main` | Compare the merge base with `origin/main`, showing changes on the remote-tracking side. |

This article accompanies the blog post [understanding Git Remotes](../../blog/posts/understanding-git-remotes.md)