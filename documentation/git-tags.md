# Module 05 — Git Tags

## Objective

Understand how Git tags identify specific commits and how to inspect historical versions using tags.

## 1. Create lightweight tags

```bash
git tag v1
git tag v1-beta HEAD~1
```

- `v1` points to the current commit (`HEAD`).
- `v1-beta` points to the parent of the current commit (`HEAD~1`).

## 2. List and inspect tags

```bash
git tag
git show v1
git show v1-beta
git show-ref --tags
```

`git show` displays the commit and its associated changes. `git show-ref --tags` displays the references stored for tags.

For lightweight tags, the reference points directly to the target commit object.

## 3. Check out a tagged commit

```bash
git switch --detach v1-beta
git status
git log --oneline -1
cat hello.sh
```

The repository moves to the commit referenced by `v1-beta`. Git reports a detached HEAD because HEAD points directly to a commit rather than a branch.

Repeat with the other tag:

```bash
git switch --detach v1
git log --oneline -1
cat hello.sh
```

Return to the main branch:

```bash
git switch main
git status
git branch
git log --oneline -1
```

## 4. Audit questions

**What is a Git tag?**

A reference to a specific Git object, commonly a commit, used to identify milestones such as releases.

**What is the difference between a branch and a tag?**

A branch is a movable reference that advances when new commits are made on it. A tag normally remains fixed at the object it identifies.

**What is the difference between lightweight and annotated tags?**

A lightweight tag is a simple reference to an object. An annotated tag is a separate Git object containing metadata such as a tagger, date, message, and optionally a signature.

**What does `HEAD~1` mean?**

The first parent of the commit currently referenced by HEAD.

**Does creating a tag move HEAD?**

No. Creating a tag adds a reference; it does not change the current checkout.

**Why does Git show `detached HEAD` after switching to a tag?**

Because HEAD points directly to the tagged commit rather than to a branch.

**How do you return to the main branch?**

```bash
git switch main
```

## Result

Created and inspected two lightweight tags, checked out both historical commits, verified their file contents, and returned safely to `main`.
