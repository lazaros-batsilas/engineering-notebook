## Troubleshooting and Diagnostics
### Simple grep and sed

### A.1. grep Does Not Return Any Results

A search may produce no output even though the command has executed successfully.

For example:

```bash
grep -rnF '../../images/' docs/
echo $?
```

The exit status of `grep` provides additional information:

| Exit Status | Meaning |
| --- | --- |
| `0` | At least one matching line was found. |
| `1` | No matching lines were found. |
| `2` | An error occurred (GNU grep). |

An exit status of `1` does not indicate a command execution error.

If no matches are found, verify:

- The spelling and capitalization of the search pattern.
- The directory being searched.
- Whether the relevant files have been saved.
- Whether the pattern should be interpreted literally or as a regular expression.

The exit status must be inspected immediately after executing the command.

### A.2. grep Returns Unexpected Matches

Consider the following search:

```bash
grep -rn '../../images/' docs/
```

By default, `grep` interprets the pattern as a basic regular expression. A dot matches any single character, rather than a literal dot.

For literal searches, use the `-F` option:

```bash
grep -rnF '../../images/' docs/
```

Alternatively, escape the dots explicitly:

```bash
grep -rn '\.\./\.\./images/' docs/
```

Both corrected commands search for the intended literal path.

Fixed-string matching is generally preferable when searching for known paths, URLs or configuration values that do not require regular expressions.

### A.3. The Search Is Case-Sensitive

A search for a technology name may fail to identify variations in capitalization.

For example:

```bash
grep -rnF 'PostgreSQL' docs/
```

This does not match `postgresql` or `POSTGRESQL`.

To perform a case-insensitive search:

```bash
grep -rniF 'PostgreSQL' docs/
```

Case-insensitive searches are useful when investigating inconsistent terminology.

However, matching different capitalization variants does not necessarily mean that all occurrences should receive the same replacement.

### A.4. The Search Includes Unrelated Files

A recursive search from the project root may include generated website files, virtual environment dependencies or other unrelated content.

For example:

```bash
grep -rnF 'PostgreSQL' .
```

Restrict the search to the relevant documentation directory:

```bash
grep -rnF 'PostgreSQL' docs/
```

To search only Markdown files:

```bash
grep -rnF --include='*.md' 'PostgreSQL' docs/
```

Alternatively, exclude specific directories:

```bash
grep -rnF --exclude-dir=.venv --exclude-dir=site --exclude-dir=.git 'PostgreSQL' .
```

Within a Git repository, another useful alternative is:

```bash
git grep -nF 'PostgreSQL' -- '*.md'
```

By default, `git grep` searches tracked files in the working tree, whereas recursive `grep` can also search untracked files.

Choose the search scope according to the intended operation.

### A.5. The Search Produces Too Much Output

A recursive search may return a large number of matching lines, making it difficult to identify the affected files.

To display only the names of files containing matches:

```bash
grep -rlF '../../images/' docs/
```

To count matching lines in each file:

```bash
grep -rcF '../../images/' docs/
```

To display matching lines together with their filenames and line numbers:

```bash
grep -rnFH '../../images/' docs/
```

Note that the `-c` option counts matching lines, not individual occurrences of the pattern.

These commands provide different levels of detail when investigating the scope of a potential modification.

### A.6. sed Does Not Modify the Original File

The following command displays the transformed content:

```bash
sed 's/PostgreSQL/MySQL/g' example.md
```

However, the original file remains unchanged.

By default, `sed` reads its input, applies the specified transformations and writes the result to standard output.

To modify the original file:

```bash
sed -i 's/PostgreSQL/MySQL/g' example.md
```

The default behaviour is particularly useful for previewing transformations before applying them.

!!! warning
    Avoid redirecting the output of sed directly into its own input file:

    ```bash
    sed 's/PostgreSQL/MySQL/g' example.md > example.md
    ```

    The shell may truncate the file before sed reads it, resulting in data loss.

### A.7. sed Replaces Only the First Occurrence on Each Line

Consider a line containing multiple occurrences of the same term:

```text
PostgreSQL supports features specific to PostgreSQL.
```

The following command replaces only the first occurrence on each line:

```bash
sed 's/PostgreSQL/MySQL/' example.md
```

To replace all occurrences on each line, use the global substitution flag:

```bash
sed 's/PostgreSQL/MySQL/g' example.md
```

The `g` flag applies to occurrences within each individual line. It is not responsible for processing multiple files or multiple lines.

### A.8. Special Characters Cause Incorrect Substitutions

When replacing a version number, the following command may match unintended strings:

```bash
sed 's/3.11/3.12/g' example.md
```

The dot in the search pattern is interpreted as a regular expression metacharacter.

Escape the dot to match it literally:

```bash
sed 's/3\.11/3.12/g' example.md
```

The search pattern and replacement string follow different rules.

In this example, the dot must be escaped in the search pattern but does not require escaping in the replacement string.

Other characters, such as `&` and backslashes, may have special meanings in the replacement string.

Always preview substitutions involving special characters before modifying files.

### A.9. File Paths Make Substitution Expressions Difficult to Read

The conventional substitution delimiter is a forward slash.

When working with file paths, forward slashes within the pattern and replacement must be escaped:

```bash
sed 's/\.\.\/\.\.\/images\//..\/images\//g' example.md
```

An alternative delimiter makes the expression easier to read:

```bash
sed 's|\.\./\.\./images/|../images/|g' example.md
```

The two expressions perform the same substitution.

Alternative delimiters are particularly useful when modifying file paths and URLs.

### A.10. A Substitution Modifies the Wrong Files

Relative paths may require different replacements depending on the location of each Markdown file.

For example:

- Files in `docs/blog/posts/` may require `../../images/`.
- Files in `docs/guides/` may require `../images/`.

First, identify all affected files:

```bash
grep -rnFH '../../images/' docs/
```

Preview the substitution within the intended directory:

```bash
sed 's|\.\./\.\./images/|../images/|g' docs/guides/*.md
```

Apply the substitution only to the relevant files:

```bash
sed -i 's|\.\./\.\./images/|../images/|g' docs/guides/*.md
```

The shell expands `*.md` into matching filenames before invoking sed.

This pattern does not recursively select Markdown files in nested directories.

The scope of a search does not necessarily have to be identical to the scope of a substitution.

### A.11. sed Modifies More Content Than Intended

A broad substitution may modify occurrences that should remain unchanged.

Before applying an in-place substitution, identify the affected lines:

```bash
grep -nF 'PostgreSQL' example.md
```

Preview the transformed content:

```bash
sed 's/PostgreSQL/MySQL/g' example.md
```

If the transformation is correct, apply it while creating a backup:

```bash
sed -i.bk 's/PostgreSQL/MySQL/g' example.md
```

Compare the modified file with its backup:

```bash
diff -u example.md.bk example.md
```

If the modification is incorrect, restore the original content:

```bash
cp example.md.bk example.md
```

!!! note
    Repeating an in-place substitution with the same backup suffix may overwrite an existing backup.

    Backup files should also be reviewed before staging repository changes.

### A.12. Old References Remain After a Substitution

A substitution may complete without errors while leaving some intended occurrences unchanged.

Search for remaining occurrences of the original pattern:

```bash
grep -rnF 'PostgreSQL' docs/
```

Search for the replacement string:

```bash
grep -rnF 'MySQL' docs/
```

Possible explanations include:

- Some files were outside the substitution scope.
- The original term appeared with different capitalization.
- The shell glob did not select files in nested directories.
- The substitution pattern did not match every intended occurrence.
- Some original occurrences were intentionally preserved.

Do not assume that a successful sed execution means that a substitution actually occurred.

Review the remaining matches and determine whether further modifications are necessary.

### A.13. Unintended Changes Appear in the Git Working Tree

After performing a bulk substitution, inspect the repository:

```bash
git status --short
git diff --stat
git diff
```

To restrict the inspection to the documentation directory:

```bash
git diff -- docs/
```

These commands help identify:

- Unexpectedly modified files.
- Unintended substitutions.
- The overall extent of the changes.
- Untracked backup files.

To inspect changes that have already been staged:

```bash
git diff --staged
```

Note that ordinary `git diff` displays unstaged changes to tracked files. It does not display untracked files or changes that have already been staged.

Review the working tree before staging and committing bulk modifications.

### A.14. The Text Substitution Is Correct but the Website Is Broken

A substitution may produce the expected textual changes while introducing invalid links, incorrect image paths or malformed configuration.

After reviewing the modifications:

```bash
git diff -- docs/
```

Validate the documentation website:

```bash
mkdocs build --strict
```

Inspect the rendered website:

```bash
mkdocs serve
```

A successful text substitution does not guarantee that the resulting content is semantically or functionally correct.

Verification should therefore occur at three levels:

| Level | Verification |
| --- | --- |
| Textual | Use grep to inspect old and new occurrences. |
| Repository | Use git status and git diff to review modifications. |
| Functional | Build and inspect the resulting website. |

This combined verification procedure is particularly important when performing automated modifications across multiple documentation files.

This article accompanies the blog post [Basic grep and sed](../../blog/posts/basic-grep-and-sed.md)
