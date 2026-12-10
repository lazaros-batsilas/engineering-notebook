---
description: Assess your understanding of grep, sed, pattern matching, shell globbing, bulk text modifications and verification procedures.
---

# Grep and Sed – Knowledge Check

This knowledge check accompanies the blog post [Learning grep and sed: Beyond Manual Text Editing](../blog/posts/basic-grep-and-sed.md).

## A. Conceptual Understanding

### A.1. Pattern layers

Explain why quoting a grep pattern prevents shell expansion but does not make the pattern literal to grep.

??? success "Answer"

    Shell quoting controls shell interpretation. grep still interprets regex metacharacters unless fixed-string mode (`-F`) is used.

### A.2. Replacement semantics

Why can a literal search pattern still produce an unexpected sed replacement containing an ampersand?

??? success "Answer"

    The replacement language is separate: unescaped `&` expands to the entire match. Escape it as `\&` for a literal ampersand.

## B. Command Knowledge

### B.1. Search scope

Find literal `Python 3.12` in tracked Markdown files under docs, including nested directories, without searching generated files outside docs.

??? success "Answer"

    Use `git grep -nF "Python 3.12" -- "docs/*.md"` from the repository root. Git pathspec matching differs from shell glob expansion; quoting passes the pattern to Git.

### B.2. Preview versus edit

Explain how to preview a substitution on one file and then apply it with a backup on GNU sed.

??? success "Answer"

    Use `sed 's/old/new/g' file.md` to preview, then `sed -i.bak 's/old/new/g' file.md`. Inspect the diff and remove backups only after verification.

## C. Output Interpretation

### C.1. Relative image paths

A file moves one directory upward. Its image link changes from `[Diagram](../../images/diagram.png)` to `[Diagram](../images/diagram.png)`. Explain why a global replacement across all files is unsafe.

??? success "Answer"

    Relative paths are resolved from each source location. Only files whose relative relationship changed need edits; unchanged files may still require the original path.

### C.2. Regex false positives

A search for `3.12` returns `3x12` and `3.12.1`. Explain each match and how to distinguish exact version tokens.

??? success "Answer"

    The dot matches any character in regex; a substring match can include a longer version. Use literal matching for discovery and explicit token boundaries for replacement.

## D. Practical Application

### D.1. Version migration

Replace standalone `Python 3.12` but not `Python 3.12.1` or `Python 3.120` in tracked Markdown files. Design a safe workflow.

??? success "Answer"

    Discover with git grep -F. Use GNU sed extended regex with a boundary excluding digits and dots, e.g. `s/Python 3\.12([^[:alnum:]_.]|$)/Python 3.13\1/g`; this consumes a delimiter, so test adjacent matches and repeat or use a lookaround-capable tool when necessary. Preview representative cases, restrict files, inspect git diff and build.

### D.2. Filename safety

A bulk edit pipeline breaks on filenames containing spaces. Redesign file selection and argument passing.

??? success "Answer"

    Use NUL-delimited paths, e.g. `git grep -lzF old -- docs/ | xargs -0 -r sed -i 's/old/new/g'` on GNU tools, after previewing and ensuring a clean baseline.

## E. Troubleshooting

### E.1. Unexpected duplication

A replacement intended to produce Git & GitHub instead produces Git Git GitHub. Diagnose and correct it.

??? success "Answer"

    Sed expands & to the matched text. Use `sed 's/Git/Git \& GitHub/g' example.md` and preview before editing.
