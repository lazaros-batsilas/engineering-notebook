---
description: Assess your understanding of grep, sed, pattern matching, shell globbing, bulk text modifications and verification procedures.
---

# Grep and Sed – Knowledge Check

This knowledge check accompanies the blog post [Learning grep and sed: Beyond Manual Text Editing](../blog/posts/basic-grep-and-sed.md).

## A. Conceptual Understanding

### A.1. Searching and Transforming Text

What are the fundamental differences between `grep` and `sed`?

Why are they particularly useful when used together?

??? success "Answer"

    `grep` searches input for matching patterns and normally displays the matching lines.

    `sed` is a stream editor that can apply transformations to its input, including text substitutions.

    By default, neither command modifies the original input files.

    They complement each other in automated editing workflows:

    - Use grep to identify affected content.
    - Use sed to preview and perform modifications.
    - Use grep again to verify the resulting content.

### A.2. Literal Strings and Regular Expressions

What is the difference between fixed-string matching and regular expression matching?

Why might fixed-string matching be preferable when searching for file paths, URLs or software version numbers?

??? success "Answer"

    Fixed-string matching interprets the search pattern literally.

    Regular expression matching interprets certain characters as metacharacters with special meanings.

    For example, a dot in a regular expression matches any single character in normal line-oriented processing.

    Searching for `3.11` as a regular expression may therefore also match strings such as `3x11`.

    When searching for known literal strings, the `-F` option of grep avoids unintended regular expression interpretation.

    Alternatively, regular expression metacharacters can be escaped explicitly.

### A.3. Search Scope and Modification Scope

Why might a recursive search cover the entire documentation directory while the corresponding substitution is restricted to a particular subdirectory?

??? success "Answer"

    A broad search helps identify all potentially relevant occurrences.

    However, not every occurrence necessarily requires the same modification.

    For example, relative image paths depend on the location of the Markdown file containing them.

    Files in `docs/blog/posts/` may correctly reference images using `../../images/`, whereas files directly within `docs/guides/` may require `../images/`.

    The search scope identifies potential changes.

    The modification scope determines where those changes should actually be applied.

    Keeping these scopes separate reduces unintended modifications.

## B. Command Knowledge

### B.1. Basic Search Options

Explain the purpose of each option in the following command:

```bash
grep -rnFH '../../images/' docs/
```

How would you make the search case-insensitive?

??? success "Answer"

    | Option | Purpose |
    | --- | --- |
    | `-r` | Search directories recursively |
    | `-n` | Display matching line numbers |
    | `-F` | Interpret the pattern as a fixed string |
    | `-H` | Explicitly display filenames |

    To perform a case-insensitive search, add `-i`:

    ```bash
    grep -rniFH '../../images/' docs/
    ```

    The search begins within the `docs/` directory.

### B.2. Controlling Search Scope

Provide commands to search for the literal string `PostgreSQL`:

1. Recursively within `docs/`, considering only Markdown files.
2. Recursively from the project root, excluding `.venv`, `site` and `.git`.
3. Within tracked Markdown files in the Git repository.

??? success "Answer"

    **Search Markdown files within docs**

    ```bash
    grep -rnF --include='*.md' 'PostgreSQL' docs/
    ```

    **Exclude unrelated directories**

    ```bash
    grep -rnF --exclude-dir=.venv --exclude-dir=site --exclude-dir=.git 'PostgreSQL' .
    ```

    **Search tracked Markdown files**

    ```bash
    git grep -nF 'PostgreSQL' -- '*.md'
    ```

    By default, git grep searches tracked files in the working tree.

    Recursive grep can also search untracked files.

### B.3. Controlling Search Output

Provide commands to:

1. List only the filenames containing `PostgreSQL`.
2. Count the matching lines in each searched file.
3. Display matching lines with their filenames and line numbers.

Restrict all searches to `docs/`.

??? success "Answer"

    ```bash
    grep -rlF 'PostgreSQL' docs/
    grep -rcF 'PostgreSQL' docs/
    grep -rnFH 'PostgreSQL' docs/
    ```

    The `-l` option displays matching filenames.

    The `-c` option counts matching lines rather than individual occurrences.

    The final command provides more detailed information about the location and content of each matching line.

### B.4. Anatomy of a sed Substitution

Explain the components of the following command:

```bash
sed -i.bk 's|\.\./\.\./images/|../images/|g' docs/guides/*.md
```

??? success "Answer"

    | Component | Purpose |
    | --- | --- |
    | `-i.bk` | Modify files in place while creating backups with the `.bk` suffix |
    | `s` | Perform a substitution |
    | `\|` | Separate the search pattern, replacement and flags |
    | `\.\./\.\./images/` | Match the literal original path |
    | `../images/` | Replacement string |
    | `g` | Replace all matching occurrences on each line |
    | `docs/guides/*.md` | Select Markdown files directly within the guides directory |

    The alternative delimiter avoids escaping every forward slash in the paths.

    The dots must be escaped in the search pattern because they are regular expression metacharacters.

    They do not require escaping in the replacement string.

    The shell expands the file glob before invoking sed.

## C. Output Interpretation

### C.1. grep Exit Status

Consider the following command:

```bash
grep -rnF 'PostgreSQL' docs/
echo $?
```

Interpret each possible exit status:

- `0`
- `1`
- `2`

Does an exit status of `1` necessarily indicate a problem with the command?

??? success "Answer"

    For GNU grep:

    | Exit status | Meaning |
    | --- | --- |
    | `0` | At least one matching line was found |
    | `1` | No matching lines were found |
    | `2` | An error occurred |

    An exit status of `1` is not a command execution error.

    For example, after replacing all intended occurrences of a term, an exit status of `1` may be the expected result.

    The exit status must be inspected immediately after executing grep because subsequent commands overwrite `$?`.

### C.2. Matching Lines versus Matching Occurrences

Consider the following file, `example.md`:

```text
PostgreSQL supports PostgreSQL extensions.
MySQL is a relational database.
PostgreSQL and MySQL are database systems.
```

What output would the following command produce?

```bash
grep -cF 'PostgreSQL' example.md
```

Why?

??? success "Answer"

    ```text
    2
    ```

    Two lines contain the search pattern.

    Although the file contains three occurrences of `PostgreSQL`, the `-c` option counts matching lines, not individual occurrences.

### C.3. Regular Expression Interpretation

Consider the following file:

```text
Python 3.11
Python 3x11
Python 3.12
Python 3-11
```

Determine the output of each command:

```bash
grep '3.11' example.md
grep -F '3.11' example.md
grep '3\.11' example.md
```

??? success "Answer"

    **First command**

    ```text
    Python 3.11
    Python 3x11
    Python 3-11
    ```

    The dot matches any single character.

    **Second command**

    ```text
    Python 3.11
    ```

    The `-F` option interprets the pattern literally.

    **Third command**

    ```text
    Python 3.11
    ```

    Escaping the dot explicitly produces the same matching behaviour in this example.

### C.4. Substitution Behaviour

Consider the following file:

```text
PostgreSQL and PostgreSQL extensions.
PostgreSQL configuration.
MySQL configuration.
```

Determine the output of each command:

```bash
sed 's/PostgreSQL/MySQL/' example.md
sed 's/PostgreSQL/MySQL/g' example.md
```

Does either command modify the original file?

??? success "Answer"

    **Without the global substitution flag**

    ```text
    MySQL and PostgreSQL extensions.
    MySQL configuration.
    MySQL configuration.
    ```

    **With the global substitution flag**

    ```text
    MySQL and MySQL extensions.
    MySQL configuration.
    MySQL configuration.
    ```

    Without `g`, sed replaces only the first matching occurrence on each line.

    With `g`, sed replaces all matching occurrences on each line.

    Neither command modifies the original file because the `-i` option is absent.

    Both commands write their transformed output to standard output.

## D. Practical Application

### D.1. Updating Relative Image Paths

Consider the following documentation structure:

```text
docs/
├── images/
│   └── diagram.png
├── blog/
│   └── posts/
│       └── example.md
└── guides/
    ├── first-guide.md
    ├── second-guide.md
    └── troubleshooting/
        └── example-troubleshooting.md
```

All Markdown files currently reference the image using:

```markdown
![Diagram](../../images/diagram.png)
```

Determine which files require modification.

Then provide commands to identify, preview, apply and verify the necessary substitutions.

??? success "Answer"

    The blog post and troubleshooting article are located two directory levels below `docs/`.

    Their existing relative paths are correct.

    The two guide files are located only one directory level below `docs/`.

    Their image references must therefore become:

    ```markdown
    ![Diagram](../images/diagram.png)
    ```

    **Identify affected content**

    ```bash
    grep -rnFH '../../images/' docs/
    ```

    **Preview the substitutions**

    ```bash
    sed 's|\.\./\.\./images/|../images/|g' docs/guides/*.md
    ```

    **Apply the substitutions**

    ```bash
    sed -i 's|\.\./\.\./images/|../images/|g' docs/guides/*.md
    ```

    The shell glob selects Markdown files directly within `docs/guides/`, without selecting nested troubleshooting files.

    **Verify the modifications**

    ```bash
    grep -nFH '../../images/' docs/guides/*.md
    git diff -- docs/guides/
    ```

    Review the resulting changes and confirm that the nested files remain unchanged.

    Finally, validate the website:

    ```bash
    mkdocs build --strict
    mkdocs serve
    ```

    Remaining occurrences of the original path elsewhere in the documentation may be correct and should not automatically be replaced.

### D.2. Updating Python Version References

The Markdown files directly within `docs/guides/` contain references to Python 3.11.

Update the literal version string `3.11` to `3.13`, without matching strings such as `3x11`.

Preview the modifications before applying them.

??? success "Answer"

    **Identify existing references**

    ```bash
    grep -nFH '3.11' docs/guides/*.md
    ```

    **Preview the substitution**

    ```bash
    sed 's/3\.11/3.13/g' docs/guides/*.md
    ```

    **Apply the substitution**

    ```bash
    sed -i 's/3\.11/3.13/g' docs/guides/*.md
    ```

    **Verification**

    ```bash
    grep -nFH '3.11' docs/guides/*.md
    grep -nFH '3.13' docs/guides/*.md
    git diff -- docs/guides/
    ```

    The escaped dot ensures literal matching.

    However, this is still a substring substitution. It may also match a longer version string such as `3.11.8`.

    Review the original matches to determine whether additional pattern restrictions are necessary.

    Updating documentation does not upgrade the installed Python interpreter.

### D.3. Backup, Comparison and Restoration

You want to replace `PostgreSQL` with `MySQL` in `example.md`.

The file contains important uncommitted changes that must not be lost.

Perform the substitution while retaining a backup, inspect the differences and restore the original content if the substitution is incorrect.

??? success "Answer"

    First, inspect the original matches:

    ```bash
    grep -nF 'PostgreSQL' example.md
    ```

    Preview the transformation:

    ```bash
    sed 's/PostgreSQL/MySQL/g' example.md
    ```

    Ensure that the intended backup filename is not already in use.

    Apply the substitution while creating a backup:

    ```bash
    sed -i.bk 's/PostgreSQL/MySQL/g' example.md
    ```

    Compare the modified file with its backup:

    ```bash
    diff -u example.md.bk example.md
    ```

    If the substitution is incorrect, restore the original content:

    ```bash
    cp example.md.bk example.md
    ```

    Verify that the restored file matches the backup:

    ```bash
    diff -u example.md.bk example.md
    ```

    No output indicates identical file content.

    Unlike restoring the file from the last Git commit, restoring from this backup preserves the uncommitted content that existed before the substitution.

    Repeating the substitution with the same backup suffix may overwrite the previous backup.

### D.4. Comprehensive Verification Workflow

You have completed a bulk substitution across several Markdown files.

Describe a verification procedure covering:

1. Textual correctness.
2. Repository changes.
3. Website functionality.

??? success "Answer"

    **Textual verification**

    ```bash
    grep -rnF 'PostgreSQL' docs/
    grep -rnF 'MySQL' docs/
    ```

    Inspect remaining original occurrences and the resulting replacement occurrences.

    Determine whether each is appropriate in its context.

    **Repository verification**

    ```bash
    git status --short
    git diff --stat
    git diff -- docs/
    ```

    Inspect unexpectedly modified files, unintended substitutions and untracked backup files.

    If changes have already been staged, also inspect:

    ```bash
    git diff --staged
    ```

    Ordinary git diff does not display staged changes or untracked file contents.

    **Functional verification**

    ```bash
    mkdocs build --strict
    mkdocs serve
    ```

    Inspect the rendered website and confirm that links, images and other affected content function correctly.

    A successful substitution establishes neither semantic correctness nor website functionality.

    All three verification levels are therefore important.

## E. Troubleshooting

### E.1. Original File Becomes Empty

A developer attempts to modify a file using:

```bash
sed 's/PostgreSQL/MySQL/g' example.md > example.md
```

After executing the command, the file is empty.

Explain what happened and how the problem could have been prevented.

??? success "Answer"

    The shell processes the output redirection before executing sed.

    Opening `example.md` for output truncates its existing contents.

    Consequently, sed may receive an empty input file.

    **Prevention**

    Use a different output filename:

    ```bash
    sed 's/PostgreSQL/MySQL/g' example.md > example-modified.md
    ```

    Alternatively, use an in-place substitution with a backup:

    ```bash
    sed -i.bk 's/PostgreSQL/MySQL/g' example.md
    ```

    **Recovery**

    Check whether a backup or previously committed version exists.

    Inspect the repository state:

    ```bash
    git status --short
    git diff -- example.md
    ```

    Git may allow recovery of previously committed or staged content.

    However, uncommitted changes that were never staged or backed up may not be recoverable through Git.

    Avoid further modifications until the available recovery sources have been identified.

### E.2. Original References Remain After Substitution

The following command completes successfully:

```bash
sed -i 's/PostgreSQL/MySQL/g' docs/guides/*.md
```

However, a subsequent recursive search still identifies several occurrences of `PostgreSQL`.

What could explain this behaviour?

How would you investigate the remaining occurrences?

??? success "Answer"

    Possible explanations include:

    - Some files are located in nested directories.
    - Some files are outside the guides directory.
    - Some files do not match the `*.md` glob.
    - Some occurrences were intentionally preserved.

    **Diagnosis**

    ```bash
    grep -rnFH 'PostgreSQL' docs/
    ```

    To investigate capitalization variants that the original substitution would also have missed:

    ```bash
    grep -rniFH 'PostgreSQL' docs/
    ```

    Inspect the filenames and matching lines.

    Determine whether the remaining occurrences were within the intended modification scope.

    **Resolution**

    Apply additional targeted substitutions only where necessary.

    Do not automatically replace every remaining occurrence.

    **Verification**

    ```bash
    git diff -- docs/
    ```

    A successful sed execution does not guarantee that any substitution occurred or that every intended occurrence was modified.

### E.3. Unexpected Replacement Content

A developer wants to replace `Git` with the literal text `Git & GitHub`.

The following command is executed:

```bash
sed 's/Git/Git & GitHub/g' example.md
```

For an input line containing only `Git`, the output is:

```text
Git Git GitHub
```

Explain why this happens and correct the command.

??? success "Answer"

    In a sed replacement string, `&` represents the entire matched text.

    Since the matched text is `Git`, sed expands the ampersand into another occurrence of `Git`.

    To insert a literal ampersand, escape it:

    ```bash
    sed 's/Git/Git \& GitHub/g' example.md
    ```

    Expected output:

    ```text
    Git & GitHub
    ```

    The search pattern and replacement string follow different interpretation rules.

    A character that is literal in one context may have a special meaning in the other.

    Preview the corrected substitution before applying it in place.
