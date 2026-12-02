# Module 10 — Conflicts, Merging and Rebasing

## Objective

Understand how Git integrates changes from different branches, how merge conflicts happen, how to resolve them, and how rebasing changes commit history.

This module covers:

- Merging divergent branches
- Understanding merge commits
- Creating and resolving merge conflicts
- Understanding `ours` and `theirs`
- Rebasing a branch
- Resolving conflicts during rebase
- Fast-forward merging
- Comparing merge and rebase histories

---

## 1. Initial Branch Situation

Before starting, the repository had two diverged branches:

- `main` contained the README commit.
- `greet` contained the reusable greeter implementation.

The common ancestor was:

```text
c6fea99 Add Makefile to run hello script
```

Initial history:

```text
* 39f0caf (main) Add project README
| * f005126 (greet) Use reusable greeter in hello script
| * 9efe8d1 Add reusable greeter function
|/
* c6fea99 Add Makefile to run hello script
```

The branches had different commits after their common ancestor.

## 2. Merge Main into Greet

Switched to `greet`:

```bash
git switch greet
```

Merged `main`:

```bash
git merge main
```

Git reported:

```text
Merge made by the 'ort' strategy.
 README.md | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
```

This was a **three-way merge**, not a fast-forward merge.

Because the branches had diverged, Git created a merge commit:

```text
20d7c8d Merge branch 'main' into greet
```

The `ort` strategy is Git's default strategy for ordinary two-branch merges.

### Result

The `greet` branch now contained the README from `main`, while preserving its own commits.

## 3. Create a Merge Conflict

Switched to `main`:

```bash
git switch main
```

Changed `lib/hello.sh` to ask for the user's name interactively:

```bash
#!/bin/bash
echo "What's your name"
read my_name
echo "Hello, $my_name"
```

Tested it:

```bash
bash lib/hello.sh
```

Committed the change:

```bash
git add lib/hello.sh
git commit -m "Ask for user name interactively"
```

New commit:

```text
cd78efd Ask for user name interactively
```

Then switched back to `greet` and attempted another merge:

```bash
git switch greet
git merge main
```

Git reported:

```text
Auto-merging lib/hello.sh
CONFLICT (content): Merge conflict in lib/hello.sh
Automatic merge failed; fix conflicts and then commit the result.
```

### Why did this happen?

Both branches had modified the same file, `lib/hello.sh`, in incompatible ways.

Git could not automatically decide which implementation should be kept.

### Conflict markers

The file contained markers similar to:

```text
    <<<<<<< HEAD
Current branch version
    =======
Incoming branch version
    >>>>>>> main
```

Meaning:

- `<<<<<<< HEAD`: the current branch's version.
- `=======`: separates the two versions.
- `>>>>>>> main`: the incoming branch's version.

These markers are temporary conflict indicators, not valid parts of the final script.

## 4. Resolve the Merge Conflict

Inspected the conflict:

```bash
git status
cat lib/hello.sh
```

Selected the incoming `main` version:

```bash
git checkout --theirs lib/hello.sh
```

Inspected the result:

```bash
cat lib/hello.sh
```

Staged the resolved file:

```bash
git add lib/hello.sh
```

Reviewed the staged change:

```bash
git diff --staged
```

Completed the merge:

```bash
git commit -m "Resolve hello.sh merge conflict using main version"
```

Created commit:

```text
ce66648 Resolve hello.sh merge conflict using main version
```

**Important:** `git add` marks the conflict as resolved. The merge still needed a commit to finish.

Also, selecting the `main` version of `lib/hello.sh` did not delete `lib/greeter.sh`. The file remained tracked, even though the selected script no longer used it.

## 5. Prepare for Rebase

Before rebasing, verified the branch and working tree:

```bash
git branch --show-current
git status
```

Created a backup branch:

```bash
git branch backup/pre-rebase-greet
```

This preserved the original `greet` history before rewriting it.

Reset `greet` to its original feature commit:

```bash
git reset --hard f005126
```

At this point:

- `greet` pointed to `f005126`.
- `main` pointed to `cd78efd`.
- `backup/pre-rebase-greet` pointed to `ce66648`.

The backup branch retained the original merge and conflict-resolution history.

## 6. Rebase Greet onto Main

Started the rebase:

```bash
git rebase main
```

Git successfully replayed the first commit:

```text
9efe8d1 Add reusable greeter function
```

Then stopped while replaying:

```text
f005126 Use reusable greeter in hello script
```

because `lib/hello.sh` conflicted with the version already on `main`.

### Understanding ours and theirs during rebase

During a rebase:

- `ours` represents the upstream branch being rebased onto (`main`).
- `theirs` represents the commit currently being replayed from the original branch (`greet`).

This differs from the intuitive interpretation during an ordinary merge.

Inspected the conflict:

```bash
git status
cat lib/hello.sh
```

Manually resolved the file to preserve the reusable greeter implementation:

```bash
#!/bin/bash
source lib/greeter.sh
name="$1"
if [ -z "$name" ]; then
    name="World"
fi
Greeter "$name"
```

Tested both default and custom input:

```bash
bash lib/hello.sh
bash lib/hello.sh Youssef
```

Expected output:

```text
Hello, World
Hello, Youssef
```

Staged the resolution:

```bash
git add lib/hello.sh
```

Continued the rebase:

```bash
git rebase --continue
```

Git reported:

```text
Successfully rebased and updated refs/heads/greet.
```

New commits:

```text
b07b620 Add reusable greeter function
b9740ef Use reusable greeter in hello script
```

The original commits had new hashes because rebase created new commit objects.

## 7. Verify the Rebased History

Checked the working tree:

```bash
git status
```

Expected:

```text
On branch greet
nothing to commit, working tree clean
```

Inspected the history:

```bash
git log --oneline --graph --decorate --all
```

The rebased `greet` branch now sat directly on top of `main`.

Conceptually:

```text
* b9740ef (greet) Use reusable greeter in hello script
* b07b620 Add reusable greeter function
* cd78efd (main) Ask for user name interactively
* 39f0caf Add project README
* c6fea99 Add Makefile to run hello script
```

The backup branch continued to preserve the earlier history.

## 8. Fast-Forward Merge Greet into Main

Switched to `main`:

```bash
git switch main
```

Verified the working tree:

```bash
git status
```

Merged `greet`:

```bash
git merge greet
```

Git reported:

```text
Updating cd78efd..b9740ef
Fast-forward
 lib/greeter.sh | 5 +++++
 lib/hello.sh   | 9 ++++++---
 2 files changed, 11 insertions(+), 3 deletions(-)
 create mode 100644 lib/greeter.sh
```

This was a **fast-forward merge**.

Because `main` was an ancestor of `greet`, Git did not need to create a merge commit. It simply advanced the `main` pointer to the latest commit on `greet`.

### Final verification

```bash
git status
git log --oneline --graph --decorate --all
git branch -vv
```

Final branch pointers:

```text
backup/pre-rebase-greet -> ce66648
greet                   -> b9740ef
main                    -> b9740ef
```

Both `main` and `greet` point to the same commit.

The working tree is clean.

---

## Key Concepts

### Merge

Combines the histories of two branches. When branches have diverged, Git commonly creates a merge commit with two parents.

### Fast-forward merge

Moves the current branch pointer forward when the current branch is an ancestor of the branch being merged. No merge commit is necessary.

### Merge conflict

Occurs when Git cannot automatically reconcile competing changes.

### Rebase

Replays commits from one branch onto another base. It produces new commit objects and therefore new commit hashes.

### Merge vs. Rebase

- Merge preserves the original branch topology and can create a merge commit.
- Rebase creates a more linear history by replaying commits onto a new base.
- Rebase rewrites history, so it requires care when working with shared branches.

### Backup branch

A branch can preserve a reference to a commit before a history rewrite. This makes recovery easier if something goes wrong.

### Merge vs. Rebase conflict resolution

The meanings of `ours` and `theirs` depend on the operation. During rebase, `ours` is the upstream base and `theirs` is the commit being replayed.

---

## Audit Questions and Answers

**1. What is the difference between merge and rebase?**

Merge combines branch histories and may create a merge commit. Rebase replays commits onto a new base, producing new commit hashes and generally creating a linear history.

**2. Why did the first merge create a merge commit?**

Because `main` and `greet` had diverged. Neither branch was simply ahead of the other.

**3. What is a fast-forward merge?**

A merge where Git can advance the current branch pointer to the target branch without creating a new merge commit.

**4. Why did the merge conflict happen?**

Both branches modified the same file, `lib/hello.sh`, in incompatible ways.

**5. What do conflict markers mean?**

`<<<<<<<` starts one version, `=======` separates the versions, and `>>>>>>>` identifies the other version.

**6. What does `git add` do after resolving a conflict?**

It stages the resolved file and tells Git that the conflict in that file has been addressed.

**7. Why did the commit hashes change after rebase?**

Rebase creates new commit objects. A commit's hash depends on its contents and parent references, among other metadata.

**8. During a rebase, what do ours and theirs mean?**

`ours` refers to the upstream branch being rebased onto; `theirs` refers to the commit currently being replayed.

**9. Why create a backup branch before rebasing?**

To preserve a reference to the original history so it can be recovered if the rebase goes wrong.

**10. How do you abort a merge?**

```bash
git merge --abort
```

This attempts to return the working tree and index to their state before the merge began.

**11. How do you abort a rebase?**

```bash
git rebase --abort
```

This returns the branch to its original pre-rebase state.

**12. What is the difference between `git rebase --continue` and `git commit`?**

`git rebase --continue` tells Git to continue replaying commits after resolving a rebase conflict. During an ordinary merge conflict, `git commit` completes the merge.

**13. Why should you be careful when rebasing a shared branch?**

Because rebase rewrites commit history. Other collaborators may still have references to the original commits, creating synchronization problems.

**14. Does resolving a conflict by choosing one version delete every other file introduced by that branch?**

No. Choosing a version of one conflicted file only resolves that file. Other tracked files remain unless separately removed.

**15. What is the purpose of `git branch -vv`?**

It shows local branches, their current commit references, and upstream tracking information when configured.

---

## Completion Checklist

- [x] Merged `main` into `greet`.
- [x] Created a merge commit.
- [x] Created a conflicting change.
- [x] Inspected and resolved a merge conflict.
- [x] Created a backup branch.
- [x] Reset the feature branch to its original commit.
- [x] Rebased `greet` onto `main`.
- [x] Resolved a rebase conflict.
- [x] Tested the resolved script.
- [x] Verified rewritten commit history.
- [x] Fast-forward merged `greet` into `main`.
- [x] Verified branch pointers and clean working tree.

**Module 10 status: COMPLETED.**
