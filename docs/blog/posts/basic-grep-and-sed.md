---
date: 2026-11-29
categories:
  - Linux
  - Development Environment
---

# Learning grep and sed: Beyond Manual Text Editing

A problem arose when I moved the image files from their original location in `docs/blog/images/` to a dedicated directory, `docs/images/`. This meant that I needed to update the links pointing to these images so that the images would render correctly.

Rather than doing this manually, I opted to use  `grep` and `sed`. I was already familiar with `grep`, but less so with `sed`. Here, I focus not on their full potential, but on how I applied them to this specific task.

<!-- more -->

## Searching with grep

The first step was to locate references to the image directory throughout the documentation website.

```bash
grep -rnFH "../../images/" docs/
```

The options used are:

- `-r`: Search recursively through the directory.
- `-n`: Display line numbers.
- `-H`: Display filenames alongside matching lines.
- `-F`: Interpret the search pattern as a literal string. Without this option, dots would match any single character within a line.

I also discovered that `grep` returns an exit status of `1` when no matches are found, even when the command has executed successfully

## Modifying Files with sed

I then used `sed` to update the paths. Because the Markdown files in the guides directory were located one level below `docs/`, their relative image paths needed to change from `../../images/` to `../images/`.

The corresponding command was:

```bash
sed -i 's|\.\./\.\./images/|../images/|g' docs/guides/*.md
```

The main components of this command are:

- `-i`: Modify the files in place. Without this option, the transformed content is displayed without modifying the original files.
- `s`: Perform a substitution.
- `|`: Separate the search pattern, replacement string and flags.
- `g`: Replace all occurrences of the pattern on each line.
- `\.`: Match a literal dot.
- `*.md`: Select Markdown files through shell globbing.

As a result, the images in the guide files were rendered correctly.

## What I Learned

- This example helped me understand alternative delimiters, regular expression escaping and the distinction between search patterns and replacement strings.
- It is good practice to run `sed` without the `-i` option first to preview the changes. The `-i` option can also be combined with a backup suffix. For example, `-i.bk` creates backup files with the `.bk` suffix.
- After performing a substitution, I can use `grep` to check for remaining occurrences of the original pattern and `git diff` to review the modifications.
- My most important takeaway is the value of automating repetitive text modifications. Although manual editing may initially seem easier, it can become cumbersome and error-prone when multiple files require identical changes.
- The scope of a search does not necessarily have to be the same as the scope of a substitution. For example, it may be easier to search recursively throughout the documentation directory for potentially outdated relative paths and then perform substitutions separately for each directory. This is particularly useful when the required changes depend on the location of each file.

## Supplementary Documentation

- [Basic grep and sed - Troubleshooting](../../guides/troubleshooting/basic-grep-and-sed-troubleshooting.md)
- [Basic grep and sed - Command Reference](../../guides/command-reference/basic-grep-and-sed-commands.md)
- [Basic grep and sed - Knowledge Check](../../knowledge-checks/basic-grep-and-sed-knowledge-check.md)