---
description: Assess your understanding of GitHub integration with ChatGPT, authorization, repository access, security and AI-assisted repository review.
---

# GitHub Plugin – Knowledge Check

This knowledge check accompanies the blog post [Connecting GitHub to ChatGPT](../blog/posts/connecting-github-to-chatgpt.md).

## A. Conceptual Understanding

### A.1. Permission boundaries

An integration has provider-level write permission but only read tools are enabled. Assess the claim that it is strictly read-only.

??? success "Answer"

    Tool restrictions limit exposed operations but do not revoke provider-level write authorization. A provider-enforced read-only permission is a stronger boundary.

### A.2. Evidence quality

An assistant claims it reviewed an entire repository after reading its README and three files. What can legitimately be concluded?

??? success "Answer"

    Only the inspected material is evidenced. A complete review requires an inventory, explicit scope, branch or commit identification and disclosure of unreadable files.

## C. Output Interpretation

### C.1. Partial access

Repository listing succeeds but a file fetch returns not found. Identify plausible causes without assuming the file is absent.

??? success "Answer"

    The path, case, branch or authorization may be wrong. Check the tree at the intended ref, repository scope and exact path.

### C.2. Stale evidence

Two reviews disagree about a file. One cites main and the other a commit hash. Explain how to reconcile them.

??? success "Answer"

    Resolve main to a commit and compare both snapshots. Branch names move; a commit hash identifies a fixed snapshot.

## D. Practical Application

### D.1. Least privilege

Design a repository review workflow that minimizes permissions and prevents unintended writes.

??? success "Answer"

    Limit repository scope and provider permissions where supported; expose only read tools; specify a fixed ref and review scope; verify retrieved evidence and keep changes as local proposals.

### D.2. Review completeness

Design a link audit that distinguishes verified links from inaccessible targets.

??? success "Answer"

    Inventory Markdown files, resolve relative paths against their source directories, check targets and anchors at a fixed ref, and report missing or unverified targets separately.

## E. Troubleshooting

### E.1. Revocation

Disconnecting the integration does not remove previously retrieved source text. Explain the separate actions required.

??? success "Answer"

    Revoke provider authorization if desired, disconnect the integration, and separately manage previously retrieved conversations and files. Verify provider access independently.
