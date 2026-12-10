---
date: 2026-11-26
categories:
  - Development Environment
---

# Building a Development Environment I Can Trust

Before exploring more advanced technical topics, I decided to document my development environment. The purpose was twofold: to establish an accurate record of my setup and to make it as reproducible as possible.

My existing Linux Mint installation serves as the reference environment throughout this project. Most of the tools I needed were already installed, so this exercise was primarily about verifying their availability, versions and configuration rather than starting from scratch.

<!-- more -->

## Establishing a Git workflow

Before creating the project, I reviewed a few fundamental Git settings, including the default branch name, the default editor and my commit identity.

One deliberate choice was to use a GitHub-provided `noreply` email address. This allows me to contribute publicly without exposing my personal email address in the commit history.

For GitHub authentication, I opted for SSH, which was already configured on my system. I find SSH particularly convenient when working regularly with remote repositories.

I then created the Engineering Notebook repository on GitHub, initialised it with a `README.md` and a Python-specific `.gitignore` file, and cloned it locally.

Although these steps are relatively straightforward, I believe it is worth establishing a consistent Git configuration before making the first commit.

## Getting comfortable with Markdown

I also spent some time practising Markdown, since it will be the primary format for documenting my technical knowledge and personal observations throughout this project.

What I particularly appreciate about Markdown is its simplicity. It allows me to concentrate on the content while keeping the source files readable, portable and easy to manage under version control.

## My takeaway

Setting up a development environment is not a particularly challenging task, but documenting it encourages a more systematic approach.

My advice is to verify existing configurations rather than take them for granted. Recording tool versions, configuration choices and the reasoning behind them can make troubleshooting and recreating the environment considerably easier.

I want my development environment to be something I understand and can reproduce, rather than something that simply happens to work.

## Supplementary Documentation

- [Development Environment - Technical Guide](../../guides/building-my-development-environment-guide.md)
- [Development Environment - Troublesooting](../../guides/troubleshooting/building-my-development-environment-troubleshooting.md)
- [Development Enviornment - Command Reference](../../guides/command-reference/building-my-development-environment-commands.md)
- [Development Environment - Knowledge Check](../../knowledge-checks/building-my-development-environment-knowledge-check.md)