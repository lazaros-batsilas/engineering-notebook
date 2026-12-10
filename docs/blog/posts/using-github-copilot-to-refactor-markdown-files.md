---
date: 2026-12-10
categories:
  - Learning Journey
  - Development Environment
---

# Using GitHub Copilot to refactor Markdown files

Today I experimented with GitHub Copilot, the AI assistant integrated into Visual Studio Code. My objective was to standardise the naming conventions of all Markdown file names in the Engineering Notebook project.

This task involved not only renaming files but also updating their corresponding references throughout the project.

<!-- more -->

## My experience

Copilot performed the task successfully, both renaming the files and updating the associated links.

However, I found the process somewhat difficult to follow. The output changed rapidly, making it challenging to keep track of the individual modifications as they were being performed.

Although the end result was satisfactory, I would have preferred a more transparent and controlled execution process.

## The task

The project contains five types of Markdown documents, organised into separate directories according to their purpose.

The objective was to standardise their naming conventions by using a common base name for all documents associated with the same topic, with a suffix distinguishing each document type.

The resulting directory structure and naming conventions are illustrated below:

```text
engineering-notebook/
├── mkdocs.yml
└── docs/
    ├── index.md
    ├── blog/
    │   ├── index.md
    │   └── posts/
    │       └── <name>.md
    ├── guides/
    │   ├── index.md
    │   ├── <name>-guide.md
    │   ├── troubleshooting/
    │   │   └── <name>-troubleshooting.md
    │   └── command-reference/
    │       └── <name>-commands.md
    └── knowledge-checks/
        ├── index.md
        └── <name>-knowledge-checks.md
```

## Lessons learned

For future tasks involving project-wide modifications, I intend to experiment with a more structured approach:

- Requesting an implementation plan before execution.
- Performing modifications in smaller, logical batches.
- Requesting a summary of the changes.
- Independently verifying the results using Git and MkDocs.

## Final thoughts

GitHub Copilot appears to be particularly useful for repetitive tasks involving modifications across multiple files. However, in the context of a learning project, achieving the desired result is only part of the objective. Understanding how that result was achieved is equally important.

For the time being, I intend to continue using ChatGPT as my primary AI assistant for learning, technical discussions, project planning and documentation. I will use GitHub Copilot as a complementary tool, primarily for tasks that involve direct modifications to the local project.

Rather than replacing one tool with the other, I intend to take advantage of their respective strengths while maintaining control over the development and learning process.