<!--
Purpose: Introduce Git and its core concepts.
Maintenance: Keep examples beginner-friendly and verify commands when updating them.
-->

# What Is Git?

Git is a version control system. It records changes to files over time so you can review earlier work, develop changes in parallel, and combine contributions.

Git runs on your computer. GitHub is a separate online platform that can host Git repositories and support collaboration. You can use Git without GitHub.

## Core concepts

- **Repository:** A project tracked by Git, including its files and recorded history.
- **Working tree:** The files and folders you currently see and edit.
- **Staging area:** The set of changes prepared for the next commit.
- **Commit:** A recorded set of changes with a message describing what it contains.
- **Branch:** A separate line of development within a repository.

A typical change moves through three stages:

1. Edit files in the working tree.
2. Select changes to include in the next commit by staging them.
3. Create a commit to record the staged changes in the repository history.

## Example

This small example shows the basic flow for a file named `README.md`:

```bash
git status
git add README.md
git commit -m "Add project README"
```

`git status` shows the current state of the working tree. `git add README.md` stages changes to that file, and `git commit` records the staged changes.

## Common misunderstandings

- **Git and GitHub are not the same thing.** Git is the version control system; GitHub is one service for hosting Git repositories and collaborating online.
- **Staging a change does not create a commit.** It prepares selected changes for the next commit.
- **A commit is not automatically uploaded to a remote host.** Sharing changes with a remote repository is a separate step.

## Related

- [Fundamentals overview](index.md)
