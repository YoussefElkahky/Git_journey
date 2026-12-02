# Module 04 — Check It Out

## Objective

Learn how to restore files from previous commits, use relative commit references, and retrieve the latest version of a file without moving HEAD.

Repository: `work/hello`

## 1. Understanding `git restore`

`git restore` is used to restore files in the working tree or staging area.

General syntax:

```bash
git restore [options] -- <file>
```

The `--source` option specifies where Git should retrieve the file contents.

```bash
git restore --source=<commit> -- <file>
```

This allows us to retrieve a historical version of a file without switching to that commit.

## 2. Restore the First Snapshot

Command:

```bash
git restore --source=b720c16 -- hello.sh
```

Display the file:

```bash
cat hello.sh
```

Expected content:

```bash
#!/bin/bash
echo "Hello, $1"
```

Verify the working tree:

```bash
git status
```

Git reports `hello.sh` as modified because its current contents differ from the latest committed version.

Verify HEAD:

```bash
git log --oneline -1
```

Expected:

```text
07c4a36 (HEAD -> main) Add default name support
```

**Result:** The working file was restored from the first commit, but HEAD remained unchanged.

## 3. Restore the Second Most Recent Snapshot

Git supports relative commit references.

- `HEAD` represents the current commit.
- `HEAD~1` represents the first parent of the current commit.
- `HEAD~2` represents two first-parent steps behind the current commit.

Command:

```bash
git restore --source=HEAD~1 -- hello.sh
```

Display the file:

```bash
cat hello.sh
```

Expected content:

```bash
#!/bin/bash
# Default is "World"
echo "Hello, $1"
```

Verify:

```bash
git status
git log --oneline -1
```

**Result:** The file was restored from the previous commit. HEAD remained on the latest commit in `main`.

## 4. Return to the Latest Version

The assignment requires restoring the latest version without using a specific commit hash.

We can use the branch name as the source.

Command:

```bash
git restore --source=main -- hello.sh
```

Display the file:

```bash
cat hello.sh
```

Expected content:

```bash
#!/bin/bash
# Default is "World"
name=${1:-"World"}
echo "Hello, $name"
```

Verify:

```bash
git status
```

Expected:

```text
On branch main
nothing to commit, working tree clean
```

Verify the latest commit:

```bash
git log --oneline -1
```

Expected:

```text
07c4a36 (HEAD -> main) Add default name support
```

**Result:** The working tree now matches the latest committed version on `main`.

## 5. Important Concepts

### `git restore`

Restores file contents in the working tree or staging area.

### `--source`

Specifies the commit, branch, or tree from which Git retrieves the file.

### `HEAD`

Represents the currently checked-out commit, normally through the current branch.

### Relative references

`HEAD~1` and `HEAD~2` allow us to reference earlier commits without manually specifying hashes.

### Branch references

A branch name, such as `main`, resolves to the commit currently referenced by that branch.

### Difference between `git show` and `git restore`

Display a historical file without modifying the working tree:

```bash
git show b720c16:hello.sh
```

Restore a historical file into the working tree:

```bash
git restore --source=b720c16 -- hello.sh
```

### Difference between `git restore`, `git switch`, and `git reset`

- `git restore`: restores file contents.
- `git switch`: switches branches or checks out a commit.
- `git reset`: moves the current branch reference and may also update the index and working tree.

These commands have different purposes and should not be used interchangeably.

## 6. Commands Practiced

```bash
git restore --source=b720c16 -- hello.sh
git restore --source=HEAD~1 -- hello.sh
git restore --source=main -- hello.sh
cat hello.sh
git status
git log --oneline -1
```

## 7. Completion Checklist

- [x] Restore the first snapshot.
- [x] Restore the second most recent snapshot.
- [x] Return to the latest version using the branch name.
- [x] Verify that HEAD did not move.
- [x] Verify that the working tree is clean.

**Module status: Completed.**
