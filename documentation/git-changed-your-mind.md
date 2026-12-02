# Module 06 — Changed Your Mind?

## Objective

Understand how to undo changes at different stages of Git's workflow:

- Unstaged working-directory changes
- Staged changes
- Committed changes
- Branch history and references
- Unreachable objects and garbage collection
- Amending an existing commit

---

## 1. Discard unstaged changes with `git restore`

First, modify `hello.sh`:

```bash
cat > hello.sh <<'EOF'
#!/bin/bash
# This is a bad comment. We want to revert it.
name=${1:-"World"}
echo "Hello, $name"
EOF
```

Inspect the modification:

```bash
git status
git diff
```

Discard the change:

```bash
git restore -- hello.sh
```

Verify:

```bash
git status
cat hello.sh
```

### Explanation

`git restore -- hello.sh` restores the working-directory version from the staging area (index).

Since the modification was not staged, the original version was restored.

No commit was created and Git history was not changed.

---

## 2. Unstage changes with `git restore --staged`

Modify the file again:

```bash
cat > hello.sh <<'EOF'
#!/bin/bash
# This is an unwanted but staged comment
name=${1:-"World"}
echo "Hello, $name"
EOF
```

Stage the modification:

```bash
git add hello.sh
```

Inspect the differences:

```bash
git status
git diff
git diff --staged
```

At this point:

- `git diff` shows nothing because the working directory matches the index.
- `git diff --staged` displays the staged changes.

Unstage the file:

```bash
git restore --staged -- hello.sh
```

Verify:

```bash
git status
git diff
git diff --staged
cat hello.sh
```

### Explanation

`git restore --staged -- hello.sh` restores the index from HEAD.

It removes the staged modification but preserves the modified file in the working directory.

### Important distinction

```bash
git restore -- hello.sh
```

Discards unstaged working-directory modifications.

```bash
git restore --staged -- hello.sh
```

Unstages modifications without discarding them from the working directory.

---

## 3. Reverse a commit with `git revert`

Create an unwanted committed modification:

```bash
cat > hello.sh <<'EOF'
#!/bin/bash
# This is an unwanted but committed change
name=${1:-"World"}
echo "Hello, $name"
EOF
```

Stage and commit:

```bash
git add hello.sh
git commit -m "Add unwanted comment"
```

The resulting commit was:

```text
d0a068a Add unwanted comment
```

Inspect it:

```bash
git log --oneline -3
git show --stat HEAD
```

Reverse the commit:

```bash
git revert d0a068a
```

Verify:

```bash
git log --oneline -5
git status
cat hello.sh
```

The resulting history included:

```text
5f242ec Revert "Add unwanted comment"
d0a068a Add unwanted comment
07c4a36 Add default name support
```

### Explanation

`git revert` creates a new commit that reverses the changes introduced by an earlier commit.

The original commit remains in history.

This is particularly useful when undoing changes that have already been shared with other developers.

---

## 4. Move a branch backwards with `git reset --hard`

Create a tag referencing the unwanted commit:

```bash
git tag oops d0a068a
```

Inspect the tag:

```bash
git show-ref --tags
git show --stat oops
```

Move the current branch back to `v1`:

```bash
git reset --hard v1
```

Verify:

```bash
git status
git log --oneline --decorate -5
git branch --show-current
cat hello.sh
```

The branch now points to:

```text
07c4a36 (HEAD -> main, tag: v1) Add default name support
```

### Explanation

`git reset --hard v1`:

1. Moves the current branch reference to the commit referenced by `v1`.
2. Resets the staging area.
3. Resets the working directory.

Unlike `git revert`, reset rewrites the current branch's visible history.

**Warning:** `git reset --hard` can destroy uncommitted work. Always inspect the working tree before using it.

The `oops` tag still references the unwanted commit, so it remains reachable.

---

## 5. Inspect commits outside the current branch history

Compare ordinary history:

```bash
git log --oneline
```

With all referenced history:

```bash
git log --oneline --decorate --all --graph
```

Inspect the unwanted commit:

```bash
git show oops
```

Retrieve the full object IDs:

```bash
git rev-parse oops
git rev-parse v1
```

### Explanation

`git log` normally follows commits reachable from the current HEAD.

`git log --all` includes history reachable through all references, including branches and tags.

A commit can disappear from the current branch's history without immediately being deleted from Git's object database.

---

## 6. Remove references and clean unreachable objects

Delete the tag:

```bash
git tag -d oops
```

Inspect remaining tags and history:

```bash
git tag
git log --oneline --all --decorate --graph
```

Inspect unreachable objects:

```bash
git fsck --full --no-reflogs --unreachable
```

Before garbage collection, the exercise identified unreachable objects, including:

- Commit `d0a068a` — the unwanted commit.
- Commit `5f242ec` — the revert commit.
- Associated blob and tree objects.

Inspect the reference log:

```bash
git reflog
```

Expire reflog entries:

```bash
git reflog expire --expire=now --all
```

Run garbage collection:

```bash
git gc --prune=now
```

Verify:

```bash
git fsck --full --no-reflogs --unreachable
git log --oneline --all --decorate --graph
git status
```

After garbage collection, no unreachable objects from this exercise were reported.

### Explanation

- `git tag -d` removes a tag reference.
- `git reflog` records recent changes to references.
- `git reflog expire` removes reflog entries.
- `git gc` performs repository maintenance and prunes eligible unreachable objects.

**Important:** This was a destructive cleanup exercise. Expiring reflogs and pruning immediately removes recovery opportunities. Do not casually run these commands in repositories containing work you may need to recover.

---

## 7. Add author information

Create the updated file:

```bash
cat > hello.sh <<'EOF'
#!/bin/bash
# Default is World
# Author: Youssef El-Kahky
name=${1:-"World"}
echo "Hello, $name"
EOF
```

Inspect and commit:

```bash
git diff
git status
git add hello.sh
git commit -m "Add author information"
```

Verify:

```bash
git log --oneline -3
git show --stat HEAD
cat hello.sh
```

The file author comment is:

```bash
# Author: Youssef El-Kahky
```

---

## 8. Amend the latest commit

Stage any additional changes intended for the latest commit:

```bash
git add hello.sh
```

Amend the commit without changing its message:

```bash
git commit --amend --no-edit
```

Inspect the result:

```bash
git log --oneline -3
git show --stat HEAD
```

In this exercise:

- Original commit: `72b4bfe`
- Amended commit: `4829d63`

### Explanation

`git commit --amend` replaces the latest commit with a new commit.

`--no-edit` preserves the existing commit message.

An amended commit receives a new hash because a Git commit object is immutable. Its content, metadata, or parent information determines its object ID.

If a commit has already been pushed to a shared repository, amending it rewrites history and requires extra care.

---

## 9. Audit questions and answers

### What is the difference between `restore` and `revert`?

`restore` changes file contents in the working directory or index. `revert` creates a new commit that reverses an earlier commit.

### What is the difference between `revert` and `reset`?

`revert` preserves history by adding a reversing commit. `reset` moves the current branch reference and can rewrite the branch's visible history.

### Does `git reset --hard` delete a commit immediately?

No. It moves the branch reference and resets the index and working directory. The old commit may remain reachable through another reference or reflog.

### What is an unreachable commit?

A commit that cannot be reached from the references Git considers roots, such as branches and tags.

### What does `git fsck` do?

It checks the integrity of Git objects and can report unreachable objects.

### What does `git gc` do?

It performs Git repository maintenance, including object packing and pruning eligible unreachable objects.

### Why is the reflog useful?

It records recent reference movements and can help recover commits after accidental resets or branch changes.

### What does `git commit --amend` do?

It replaces the latest commit with a new commit, allowing changes to its contents or metadata and optionally its message.

### Why does an amended commit have a different hash?

Git commit objects are immutable. Changing the commit produces a different object and therefore a different hash.

---

## 10. Final repository verification

```bash
git status
git branch --show-current
git log --oneline --decorate -5
git tag
cat hello.sh
```

The final expected state:

- Current branch: `main`
- Working tree: clean
- Existing tags: `v1` and `v1-beta`
- Latest commit message: `Add author information`
- File author comment: `Youssef El-Kahky`

## Result

Completed the Git undo and recovery workflow:

- Discarded unstaged changes.
- Unstaged modifications without discarding them.
- Reverted a committed change.
- Reset a branch to a tagged commit.
- Inspected commits reachable through tags.
- Removed a tag and inspected unreachable objects.
- Expired reflogs and performed garbage collection.
- Amended the latest commit without changing its message.

**Module 06 complete.**
