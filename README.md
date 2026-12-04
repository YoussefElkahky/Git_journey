# Git Fundamentals — Practical Project

A hands-on project covering Git fundamentals and progressively advanced repository workflows. The project uses a small Bash Hello World application as a practical workspace for learning, experimenting with, and demonstrating Git.

## Project Objectives

The goal is to build practical confidence with Git by performing real operations and examining how Git stores and manages project history.

Throughout the project, I worked with:

- Repository setup and configuration
- Staging, committing, and inspecting changes
- Navigating commit history and detached HEAD states
- Creating and managing tags
- Recovering from mistakes with `restore`, `reset`, `revert`, and `reflog`
- Moving and organizing files with Git
- Understanding Git's internal objects: blobs, trees, and commits
- Creating and managing branches
- Resolving merge conflicts
- Merging and rebasing branches
- Working with local, remote, and bare repositories

## Repository Structure

```text
git/
├── README.md
├── Makefile
├── lib/
│   ├── greeter.sh
│   └── hello.sh
├── documentation/
│   ├── git-setup.md
│   ├── git-commits.md
│   ├── git-history.md
│   ├── git-check-it-out.md
│   ├── git-tags.md
│   ├── git-changed-your-mind.md
│   ├── git-move-it.md
│   ├── git-blobs-trees-and-commits.md
│   ├── git-branching.md
│   ├── git-conflicts-merging-and-rebasing.md
│   ├── git-local-and-remote-repositories.md
│   └── git-bare-repositories.md
└── Modules/
    ├── 01.md
    ├── 02.md
    ├── 03.md
    ├── 04.md
    ├── 05.md
    ├── 06.md
    ├── 07.md
    ├── 08.md
    ├── 09.md
    ├── 10.md
    ├── 11.md
    └── 12.md
```

## Project Modules

The project is organized into 12 practical modules.

The `Modules/` directory contains the commands and execution steps performed throughout the project. Each file records the practical work for its corresponding module.

The `documentation/` directory contains detailed reports explaining the objectives, procedures, challenges, solutions, and lessons learned from each module.

### Practical Command Logs

1. [Module 01](Modules/01.md)
2. [Module 02](Modules/02.md)
3. [Module 03](Modules/03.md)
4. [Module 04](Modules/04.md)
5. [Module 05](Modules/05.md)
6. [Module 06](Modules/06.md)
7. [Module 07](Modules/07.md)
8. [Module 08](Modules/08.md)
9. [Module 09](Modules/09.md)
10. [Module 10](Modules/10.md)
11. [Module 11](Modules/11.md)
12. [Module 12](Modules/12.md)

### Detailed Documentation

1. [Git Setup](documentation/git-setup.md)
2. [Git Commits](documentation/git-commits.md)
3. [Git History](documentation/git-history.md)
4. [Git Checkout](documentation/git-check-it-out.md)
5. [Git Tags](documentation/git-tags.md)
6. [Git Changed Your Mind](documentation/git-changed-your-mind.md)
7. [Git Move It](documentation/git-move-it.md)
8. [Git Blobs, Trees, and Commits](documentation/git-blobs-trees-and-commits.md)
9. [Git Branching](documentation/git-branching.md)
10. [Git Conflicts, Merging, and Rebasing](documentation/git-conflicts-merging-and-rebasing.md)
11. [Git Local and Remote Repositories](documentation/git-local-and-remote-repositories.md)
12. [Git Bare Repositories](documentation/git-bare-repositories.md)

## Running the Example

The project includes a small Bash application that demonstrates a reusable greeting function.

Run the application using Make:

```bash
make run
```

Or execute it directly:

```bash
bash lib/hello.sh
```

To provide a name:

```bash
bash lib/hello.sh "Your Name"
```

## Reviewing the Git Work

The commit history is an important part of this project. It records the progression of the practical exercises, including changes to files, branch operations, conflict resolution, and repository workflows.

Useful commands for reviewing the work:

```bash
# Inspect the complete commit graph
git log --oneline --graph --decorate --all

# Inspect branches
git branch -avv

# Inspect tags
git tag -n

# Inspect the current repository state
git status
```

The command logs, detailed documentation, and Git history should be reviewed together:

- `Modules/` demonstrates the commands and practical execution.
- `documentation/` explains the reasoning, process, and lessons learned.
- Git history provides the record of repository changes.

## Learning Approach

This project was completed through practical command-line exercises. Rather than treating Git as a collection of commands to memorize, the work focused on understanding repository state, commit relationships, references, and the consequences of each operation.

The objective is not simply to demonstrate that a command works, but to understand what it changes and how to verify the result.