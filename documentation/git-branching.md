# Module 09 — Branching

## 1. Objective

Understand Git branches, how to create and switch between them, how changes remain isolated, and how branches can develop independently from a common ancestor.

## 2. Starting point

Before beginning, the repository was clean and the current branch was `main`.

```bash
git status
git branch --show-current
git log --oneline -4
```

Create and switch to a new branch:

```bash
git switch -c greet
```

This creates the `greet` branch and immediately checks it out.

At this point, both `main` and `greet` point to the same commit:

`c6fea99` — Add Makefile to run hello script.

## 3. Create a reusable greeter function

Create `lib/greeter.sh`:

```bash
#!/bin/bash
Greeter() {
    who="$1"
    echo "Hello, $who"
}
```

Stage and commit:

```bash
git add lib/greeter.sh
git commit -m "Add reusable greeter function"
```

Commit created:

`9efe8d1` — Add reusable greeter function.

The `greet` branch now points to this new commit. The `main` branch remains unchanged.

## 4. Use the reusable function

Replace the content of `lib/hello.sh` with:

```bash
#!/bin/bash
source lib/greeter.sh
name="$1"
if [ -z "$name" ]; then
    name="World"
fi
Greeter "$name"
```

Test the script:

```bash
bash lib/hello.sh
bash lib/hello.sh Youssef
```

Expected output:

```text
Hello, World
Hello, Youssef
```

Commit the changes:

```bash
git add lib/hello.sh
git commit -m "Use reusable greeter in hello script"
```

Commit created:

`f005126` — Use reusable greeter in hello script.

### Understanding `source`

`source lib/greeter.sh` loads the contents of the file into the current Bash process. This makes the `Greeter` function available to `hello.sh`.

By contrast:

```bash
bash lib/greeter.sh
```

starts a separate child Bash process. The function exists only in that process and disappears when it exits.

## 5. Update the Makefile

Inspect the Makefile:

```bash
cat -A Makefile
```

Its recipe must start with a literal TAB character:

```make
TARGET="lib/hello.sh"
run:
	bash ${TARGET}
```

Run the project:

```bash
make run
```

Expected output:

```text
bash "lib/hello.sh"
Hello, World
```

The Makefile was already correct, so staging it did not create a new change:

```bash
git add Makefile
git diff --staged
git commit -m "Update Makefile for reusable greeter"
```

Git reported:

```text
nothing to commit, working tree clean
```

This is expected when the staged file is identical to the committed version.

## 6. Switch to main and compare branches

Switch to `main`:

```bash
git switch main
```

Compare the selected files:

```bash
git diff main..greet -- Makefile lib/hello.sh lib/greeter.sh
```

Findings:

- `Makefile` is identical on both branches.
- `lib/greeter.sh` exists only on `greet`.
- `lib/hello.sh` has different implementations on the two branches.

The `main` branch still has the original standalone script. The `greet` branch has the reusable-function implementation.

## 7. Make an independent commit on main

Create `README.md`:

```bash
echo "This is the Hello World example from the git project." > README.md
```

Stage and inspect:

```bash
git add README.md
git diff --staged
```

Commit:

```bash
git commit -m "Add project README"
```

Commit created:

`39f0caf` — Add project README.

## 8. Inspect the branch graph

Run:

```bash
git log --oneline --graph --decorate --all
```

Relevant output:

```text
* 39f0caf (HEAD -> main) Add project README
| * f005126 (greet) Use reusable greeter in hello script
| * 9efe8d1 Add reusable greeter function
|/
* c6fea99 Add Makefile to run hello script
* e783e59 Move hello script into lib directory
* 4829d63 Add author information
```

The branches have diverged:

- `main` has its own README commit.
- `greet` has two commits implementing the reusable greeter.
- Both share `c6fea99` as their latest common ancestor.

## 9. Audit questions and answers

### Q1. What is a Git branch?

A branch is a movable reference pointing to a commit. When a new commit is made while a branch is checked out, Git advances that branch reference to the new commit.

### Q2. What is the difference between a branch and a commit?

A commit is a snapshot of the project, together with metadata and a reference to its parent commit or commits.

A branch is simply a reference to a commit. It identifies the current line of development.

### Q3. Why does main not contain `lib/greeter.sh`?

Because the file was created and committed on `greet`, not `main`.

Commits made on one branch do not automatically become part of another branch. The branches must be merged or otherwise integrated.

### Q4. What happens when we execute `git switch greet`?

Git changes the checked-out branch to `greet` and updates the working directory and index to match the snapshot referenced by that branch, provided there are no conflicting local changes.

### Q5. What does `git diff main..greet` compare?

It compares the project snapshots referenced by the tips of `main` and `greet`.

It shows the differences between the two branch tips. It does not merge the branches.

### Q6. What does `git log --oneline --graph --decorate --all` do?

- `--oneline`: Displays each commit in a compact format.
- `--graph`: Draws the commit history as a graph.
- `--decorate`: Shows branch and tag references.
- `--all`: Includes commits reachable from all references, not only the current branch.

### Q7. If I switch to `greet`, will the README committed on `main` remain in the working directory?

No. The README exists in the `main` snapshot but not in the `greet` snapshot. When switching to `greet`, Git updates the working directory to match that branch, so the README will disappear from the working directory.

It is not deleted from Git history. It remains reachable through `main`.

### Q8. Do branches create separate repositories?

No. Branches are references inside the same repository. They share the repository's object database and can share commit history.

### Q9. What is the difference between `git branch` and `git switch`?

`git branch` lists, creates, or deletes branch references.

`git switch` changes the currently checked-out branch. It can also create and switch to a branch using `git switch -c`.

## 10. Final repository state

The repository should be on `main`, with a clean working tree.

```bash
git status
git branch --show-current
git log --oneline --graph --decorate --all
```

Expected branch:

```text
main
```

Final important commits:

- `39f0caf` — Add project README (`main`)
- `f005126` — Use reusable greeter in hello script (`greet`)
- `9efe8d1` — Add reusable greeter function (`greet`)
- `c6fea99` — Common ancestor

**Module 09 completed.**
