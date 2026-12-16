---
description: Assess your understanding of grep, sed, pattern matching, shell globbing, bulk text modifications and verification procedures.
---

# Grep and Sed – Knowledge Check

This knowledge check accompanies the blog post [Learning grep and sed: Beyond Manual Text Editing](../blog/posts/basic-grep-and-sed.md).

## A. Conceptual Understanding

### A.1. Pattern layers

Explain why quoting a grep pattern prevents shell expansion but does not make the pattern literal to grep.

??? success "Answer"

    Quoting a pattern prevents the shell from interpreting certain special characters before passing the pattern to `grep`. However, `grep` still interprets the received pattern as a regular expression by default.

    For example:

    ```bash
    grep 'file.md' README.md
    ```

    The single quotes prevent shell expansion, but `grep` interprets the dot (`.`) as a regular expression metacharacter matching any single character. Consequently, the pattern may match both `file.md` and `fileXmd`.

    To search for the literal string, use the `-F` (`--fixed-strings`) option:

    ```bash
    grep -F 'file.md' README.md
    ```

    Alternatively, escape the regular expression metacharacter:

    ```bash
    grep 'file\.md' README.md
    ```

## B. Command Knowledge

### B.1. Search scope

Find literal `Python 3.12` in tracked Markdown files under docs, including nested directories, without searching generated files outside docs.

??? success "Answer"

    Use `git grep -nF "Python 3.12" -- "docs/*.md"` from the repository root.

    - `git grep`: Searches tracked files in the working tree by default.
    - `-n`: Displays the line number of each match.
    - `-F`: Interprets the search pattern as a literal string rather than a regular expression.
    - `--`: Separates command options from pathspecs.
    - `'docs/*.md'`: Restricts the search to Markdown files under `docs/`, including nested directories.

    Quoting the pathspec prevents shell expansion, allowing Git to interpret it directly.

    Unlike `grep -r`, `git grep` searches only tracked files by default, excluding untracked generated files. The pathspec also excludes files outside `docs/`.

### B.2. Preview versus edit

Explain how to preview a substitution on one file and then apply it with a backup on GNU sed.

??? success "Answer"

    1. Preview the substitution without modifying the original file:

        ```bash
        sed 's/Python 3\.12/Python 3.13/g' README.md
        ```

        By default, `sed` writes the transformed content to standard output, leaving the original file unchanged.

    2. Apply the substitution in place while creating a backup:

        ```bash
        sed -i.bak 's/Python 3\.12/Python 3.13/g' README.md
        ```

        The `-i.bak` option modifies the original file and creates a backup named `README.md.bak`.

    3. Compare the modified file with the backup:

        ```bash
        diff -u README.md.bak README.md
        ```

    4. If the file is tracked by Git, inspect the changes using:

        ```bash
        git diff -- README.md
        ```

    5. Once the changes have been verified, remove the backup:

        ```bash
        rm README.md.bak
        ```

    The dot in the search pattern is escaped (`\.`) to match a literal dot rather than any single character. The `g` flag replaces all occurrences on each line rather than only the first occurrence.
## C. Output Interpretation

### C.1. Relative image paths

A file moves one directory upward. Its image link changes from `[Diagram](../../images/diagram.png)` to `[Diagram](../images/diagram.png)`. Explain why a global replacement across all files is unsafe.

??? success "Answer"

    Relative links are resolved based on the directory containing the source Markdown file. When a file moves one directory upward, its relative links must be adjusted to reflect its new location.

    However, other Markdown files may remain in their original directories and still require the `../../images/` prefix. A global replacement of `../../images/` with `../images/` could therefore break previously valid links or redirect them to unintended targets.

    A safer approach is to:

    1. Identify the files that have been relocated.
    2. Determine the correct relative paths based on their new locations.
    3. Restrict substitutions to the affected files.
    4. Review the modifications using `git diff`.
    5. Run `mkdocs build --strict` and verify that the links resolve to the intended images.

    The correctness of a relative link depends on the locations of both the source file and the target resource. Identical link strings in different files do not necessarily refer to the same resource.

### C.2. Regex false positives

A search for `3.12` returns `3x12` and `3.12.1`. Explain each match and how to distinguish exact version tokens.

??? success "Answer"

    By default, `grep` interprets the search pattern as a regular expression.

    A search using `grep '3.12'` produces both matches for different reasons:

    - `3x12`: The dot (`.`) is a regular expression metacharacter that matches any single character.
    - `3.12.1`: The pattern matches the substring `3.12` within a longer version number.

    To eliminate the first type of unintended match, use a literal search:

    ```bash
    grep -F '3.12' README.md
    ```

    However, this still matches `3.12.1`, because `grep -F` searches for literal substrings rather than complete version tokens.

    To match `3.12` as a standalone version number, use:

    ```bash
    grep -E '(^|[^[:alnum:]_.])3\.12($|[^[:alnum:]_.])' README.md
    ```

    This expression:

    - Escapes the dot to match it literally.
    - Defines boundaries that exclude adjacent letters, digits, underscores and dots.
    - Allows the version number to appear at the beginning or end of a line.

    The `-w` option alone is insufficient because a dot is not considered a word character. Consequently, `grep -Fw '3.12'` can still match `3.12.1`.

    Literal matching and exact token matching are distinct requirements. The appropriate token boundaries depend on the version-number format being searched.

## D. Practical Application

### D.1 Update Python Version Globally

Replace standalone `Python 3.12` but not `Python 3.12.1` or `Python 3.120` in tracked Markdown files.

??? success "Answer"

    The main command for the substitution is:

    ```bash
    git grep -l -z -E '(^|[^[:alnum:]_.])Python 3\.12($|[^[:alnum:]_.])' -- 'docs/*.md' |
    xargs -0 -r sed -E -i.bak \
    ':again; s/(^|[^[:alnum:]_.])Python 3\.12($|[^[:alnum:]_.])/\1Python 3.13\2/g; t again'
    ```
    See explanations below

#### Regular Expression Semantics

`(^|[^[:alnum:]_.])Python 3\.12($|[^[:alnum:]_.])`

??? success "Part I"

    ![Regular expression semantics](../images/regex-python-version.png)

    The regular expression matches `Python 3.12` only when it is **not** immediately preceded or followed by an alphanumeric character, an underscore or a period.

#### git grep flags and options

`git grep -l -z -E <REGEX> -- 'docs/*.md`

??? success "Part II"

    - `-l`: Outputs only the filenames containing at least one match.
    - `-z`: Separates filenames using null characters rather than newlines, allowing them to be safely passed to `xargs -0`.
    - `-E`: Enables extended regular expressions (ERE).
    - `--`: Separates the command options and search pattern from the pathspec.
    - `'docs/*.md'`: Restricts the search to Markdown files under `docs/`, including nested directories. The single quotes prevent premature expansion by the shell.

#### sed flags and options

`xargs -0 -r sed -E -i.bak ':again; s/<REGEX>/\1Python 3.13\2/g; t again`

??? success "Part III"

    - `-E`: Enables extended regular expressions.
    - `-i.bak`: Modifies files in place while creating backups with the `.bak` suffix.
    - `\1`: Reinserts the content captured by the first group in parentheses in <REGEX>, preserving the character preceding `Python 3.12`, if present.
    - `\2`: Reinserts the content captured by the second group in parenthese in <REGEX>, preserving the character following `Python 3.12`, if present.

#### 'again' label

??? success "Part IV"


    - `:again`: Defines a label that serves as the entry point of the substitution loop.
    - `t again`: Conditionally branches back to the label if a substitution has succeeded.

    The combination of `:again` and `t again` ensures that adjacent matches sharing a boundary character are correctly processed.

    Consider the following example:

    ```text
    Python 3.12 Python 3.12 Python 3.12
    ```

    During the first substitution pass, the first and third occurrences are replaced, while the second is skipped. This happens because the space separating the first and second occurrences is consumed as part of the first match and cannot be reused as the left boundary of the second match during the same pass.

    ```text
    Python 3.13 Python 3.12 Python 3.13
    ```

    The conditional branch triggers another substitution pass, allowing the remaining occurrence to be replaced:

    ```text
    Python 3.13 Python 3.13 Python 3.13
    ```

    The loop terminates when no further substitutions can be performed.

### D.2. Filename safety

A bulk edit pipeline breaks on filenames containing spaces. Redesign file selection and argument passing.

??? success "Answer"


    Use null-separated filenames instead of whitespace-separated filenames to ensure that each filename is treated as a single argument.

    Problematic pipeline
    ```bash
    git grep -l -F <REGEX> -- 'docs/*.md' |
        xargs sed -i 's/<REGEX>/<REPLACE>/g'
    ```

    By default, xargs interprets whitespace as argument separators. For example, the filename: `docs/development environment.md` would be interpreted as two separate arguments. We need to provide flags for xargs to prevent this.

    - `xargs -0`	Interprets null characters as argument separators.
    - `xargs -r`	Prevents execution when no filenames are returned.

## E. Troubleshooting

### E.1. Unexpected duplication

A replacement intended to produce Git & GitHub instead produces Git Git GitHub. Diagnose and correct it.

??? success "Answer"

    The problem is that & has a special meaning in the replacement expression of sed: it represents the entire matched text.

    Escape the ampersand with a backslash (\&) to treat it as a literal character:
