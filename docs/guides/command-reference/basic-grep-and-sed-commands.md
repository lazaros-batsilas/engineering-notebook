## Comprehensive Command Reference
### Basic grep and sed

### B.1. Basic Text Searching

| Command | Description |
| --- | --- |
| `grep -rn '../../images/' docs/` | Recursively search using a basic regular expression and display matching line numbers. |
| `grep -rnF '../../images/' docs/` | Recursively search for a literal path and display matching line numbers. |
| `grep -rn '\.\./\.\./images/' docs/` | Search for a literal path using explicitly escaped regular expression metacharacters. |
| `grep -rnFH '../../images/' docs/` | Recursively search for a literal string and explicitly display filenames and line numbers. |
| `grep -rniF 'PostgreSQL' docs/` | Perform a recursive, case-insensitive, fixed-string search. |
| `grep -nF 'PostgreSQL' example.md` | Search an individual file for a literal string and display matching line numbers. |
| `echo $?` | Display the exit status of the most recently executed command. |

### B.2. Controlling the Search Scope

| Command | Description |
| --- | --- |
| `grep -rnF 'PostgreSQL' .` | Recursively search from the current working directory. |
| `grep -rnF 'PostgreSQL' docs/` | Restrict a recursive search to the documentation directory. |
| `grep -rnF --include='*.md' 'PostgreSQL' docs/` | Restrict a recursive search to Markdown files. |
| `grep -rnF --exclude-dir=.venv --exclude-dir=site --exclude-dir=.git 'PostgreSQL' .` | Recursively search while excluding specified directories. |
| `git grep -nF 'PostgreSQL' -- '*.md'` | Search tracked Markdown files for a literal string and display matching line numbers. |

### B.3. Controlling Search Output

| Command | Description |
| --- | --- |
| `grep -rlF '../../images/' docs/` | List filenames containing the specified literal string. |
| `grep -rcF '../../images/' docs/` | Count matching lines in each searched file. |

### B.4. Basic Text Substitution

| Command | Description |
| --- | --- |
| `sed 's/PostgreSQL/MySQL/' example.md` | Preview a substitution affecting the first matching occurrence on each line. |
| `sed 's/PostgreSQL/MySQL/g' example.md` | Preview a substitution affecting all matching occurrences on each line. |
| `sed -i 's/PostgreSQL/MySQL/g' example.md` | Replace all matching occurrences on each line and modify the file in place. |

### B.5. Regular Expression Escaping and Alternative Delimiters

| Command | Description |
| --- | --- |
| `sed 's/3.11/3.12/g' example.md` | Demonstrate a potentially unintended substitution in which the dot is interpreted as a regular expression metacharacter. |
| `sed 's/3\.11/3.12/g' example.md` | Preview the replacement of the literal version number `3.11` with `3.12`. |
| `sed 's/\.\.\/\.\.\/images\//..\/images\//g' example.md` | Preview a path substitution using escaped forward-slash delimiters. |
| `sed 's\|\.\./\.\./images/\|../images/\|g' example.md` | Preview the same path substitution using an alternative delimiter. |

### B.6. Bulk File Modification

| Command | Description |
| --- | --- |
| `sed 's\|\.\./\.\./images/\|../images/\|g' docs/guides/*.md` | Preview a path substitution across Markdown files directly within the guides directory. |
| `sed -i 's\|\.\./\.\./images/\|../images/\|g' docs/guides/*.md` | Apply the path substitution to the selected Markdown files in place. |

### B.7. Backup, Comparison and Restoration

| Command | Description |
| --- | --- |
| `sed -i.bk 's/PostgreSQL/MySQL/g' example.md` | Perform an in-place substitution while creating a backup with the `.bk` suffix. |
| `diff -u example.md.bk example.md` | Compare the original backup and modified file using unified diff format. |
| `cp example.md.bk example.md` | Restore the original file content from its backup. |

### B.8. Textual Verification

| Command | Description |
| --- | --- |
| `grep -rnF 'PostgreSQL' docs/` | Check for remaining occurrences of the original term. |
| `grep -rnF 'MySQL' docs/` | Inspect occurrences of the replacement term. |

### B.9. Repository Verification

| Command | Description |
| --- | --- |
| `git status --short` | Display modified, staged and untracked files in a compact format. |
| `git diff` | Inspect unstaged changes to tracked files. |
| `git diff --stat` | Display a statistical summary of unstaged changes. |
| `git diff -- docs/` | Restrict the inspection of unstaged changes to the documentation directory. |
| `git diff --staged` | Inspect staged changes relative to HEAD. |

### B.10. Functional Verification

| Command | Description |
| --- | --- |
| `mkdocs build --strict` | Validate the documentation website and treat build warnings as failures. |
| `mkdocs serve` | Start the development server to inspect the rendered website. |

### B.11. grep Options

| Option | Description |
| --- | --- |
| `-r` | Search directories recursively. |
| `-n` | Display matching line numbers. |
| `-H` | Always display filenames alongside matching lines. |
| `-F` | Interpret search patterns as fixed strings rather than regular expressions. |
| `-i` | Perform case-insensitive matching. |
| `-l` | Display only filenames containing matches. |
| `-c` | Count matching lines rather than displaying them. |
| `--include` | Restrict searched files to names matching a specified glob. |
| `--exclude-dir` | Exclude directories whose names match a specified glob. |

### B.12. sed Substitution Components

| Component | Description |
| --- | --- |
| `s` | Perform a substitution. |
| `/` | Conventional substitution delimiter. |
| `\|` | Alternative substitution delimiter. |
| `g` | Replace all matching occurrences on each line. |
| `-i` | Modify files in place. |
| `-i.bk` | Modify files in place while creating backups with the `.bk` suffix. |
| `.` | Match any single character in a regular expression, excluding a newline in normal line-oriented processing. |
| `\.` | Match a literal dot in a regular expression. |
| `&` | Represent the entire matched text when used in the replacement string. |

### B.13. Shell Components

| Component | Description |
| --- | --- |
| `'pattern'` | Preserve the literal contents of a string against shell expansion. |
| `*.md` | Expand to matching Markdown filenames in the specified directory. |
| `>` | Redirect standard output to a file, truncating an existing file before command execution. |
| `$?` | Represent the exit status of the most recently executed command. |

This article accompanies the blog post [Basic grep and sed](../../blog/posts/basic-grep-and-sed.md)