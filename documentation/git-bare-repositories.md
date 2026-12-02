# Module 12 — Bare Repositories

## Objective

Understand bare repositories, why they are used as central repositories, and how multiple working repositories exchange commits through a bare repository.

## Environment

Project directory:

```text
/mnt/workshop/NextEra/Modules/Git/
```

Repositories:

- `work/hello` — original working repository.
- `work/cloned_hello` — second working clone.
- `work/hello.git` — bare repository.

Remote alias:

- `shared` — local bare repository.

---

## 1. Inspect the original repository

Before creating the bare repository, inspected the original repository:

```bash
git branch -vv
git status
```

Branches:

```text
backup/pre-rebase-greet ce66648
greet                  b9740ef
main                   493214f
```

Working tree:

```text
On branch main
nothing to commit, working tree clean
```

The repository was clean and ready to be used as the source.

## 2. Create a bare repository

From the `work` directory:

```bash
git clone --bare hello hello.git
```

Output:

```text
Cloning into bare repository 'hello.git'...
done.
```

### What is a bare repository?

A normal Git repository contains:

- A `.git` directory holding Git's internal database.
- A working tree containing the checked-out project files.

A bare repository contains the Git database directly at its root and has no working tree.

Typical structure:

```text
hello.git/
├── config
├── description
├── HEAD
├── hooks/
├── info/
├── objects/
├── packed-refs
└── refs/
```

### Why use bare repositories?

Bare repositories are commonly used as central repositories because they:

- Store Git objects and references.
- Allow multiple developers to push and fetch changes.
- Do not require a checked-out working tree.
- Avoid conflicts caused by server-side working-tree modifications.

## 3. Verify the bare repository

Inspected its contents:

```bash
ls -la hello.git
```

Confirmed its type:

```bash
git --git-dir=hello.git rev-parse --is-bare-repository
```

Output:

```text
true
```

Inspected its branches:

```bash
git --git-dir=hello.git branch
```

Output:

```text
backup/pre-rebase-greet
greet
* main
```

The bare repository contained all three branches.

## 4. Add the bare repository as a remote

Navigated to the original repository:

```bash
cd /mnt/workshop/NextEra/Modules/Git/work/hello
```

Added the bare repository:

```bash
git remote add shared ../hello.git
```

Verified:

```bash
git remote -v
```

Output:

```text
shared  ../hello.git (fetch)
shared  ../hello.git (push)
```

The relative path works because `hello` and `hello.git` are sibling directories inside `work`.

## 5. Push existing branches

Executed:

```bash
git push shared main
git push shared greet
git push shared backup/pre-rebase-greet
```

All three commands returned:

```text
Everything up-to-date
```

This was expected because the bare clone already contained those branches and their commits.

## 6. Create a new commit in the original repository

Modified `README.md`:

```text
This is the Hello World example from the git project.
Updated through the shared bare repository.
```

Inspected the change:

```bash
git status
git diff
```

Staged and committed:

```bash
git add README.md
git commit -m "Update README through shared repository"
```

Created commit:

```text
00cf7c3 Update README through shared repository
```

## 7. Push the new commit to the bare repository

Executed:

```bash
git push shared main
```

Output:

```text
To ../hello.git
   493214f..00cf7c3  main -> main
```

The bare repository's `main` branch was updated.

Verified:

```bash
git ls-remote shared refs/heads/main
```

Output:

```text
00cf7c34bed886fddea8b661a7752469dc418318 refs/heads/main
```

The new commit was successfully stored in the bare repository.

## 8. Connect the second clone to the bare repository

Navigated to:

```bash
cd /mnt/workshop/NextEra/Modules/Git/work/cloned_hello
```

Added the bare repository as another remote:

```bash
git remote add shared ../hello.git
```

Verified:

```bash
git remote -v
```

The clone now had three remotes:

- `origin` — original local repository.
- `gitea` — hosted Gitea repository.
- `shared` — local bare repository.

## 9. Fetch from the bare repository

Executed:

```bash
git fetch shared
```

Git downloaded the new commit and created remote-tracking branches:

```text
shared/backup/pre-rebase-greet
shared/greet
shared/main
```

Inspected the commit graph:

```bash
git log --oneline --decorate --all -8
```

Relevant output:

```text
00cf7c3 (shared/main, shared/HEAD) Update README through shared repository
493214f (origin/main, gitea/main, main) Update README in original repository
```

At this point:

- `shared/main` pointed to `00cf7c3`.
- Local `main` still pointed to `493214f`.

This demonstrated that fetching updates remote-tracking references without automatically integrating changes into the current local branch.

## 10. Pull the new commit

Switched to `main`:

```bash
git switch main
```

Integrated the bare repository's branch:

```bash
git pull shared main
```

Output:

```text
Updating 493214f..00cf7c3
Fast-forward
 README.md | 3 ++-
 1 file changed, 2 insertions(+), 1 deletion(-)
```

Git performed a fast-forward update.

Verified the README:

```bash
cat README.md
```

Output:

```text
This is the Hello World example from the git project.
Updated through the shared bare repository.
```

Verified the latest commit:

```bash
git log -1 --oneline
```

Output:

```text
00cf7c3 Update README through shared repository
```

## 11. Understand the upstream difference

After pulling from `shared`, `git status` reported:

```text
Your branch is ahead of 'gitea/main' by 1 commit.
```

This was expected.

The local `main` branch had advanced to `00cf7c3`, but `gitea/main` remained at `493214f`.

Pulling from one remote does not automatically update other remotes.

The final state:

```text
Local main: 00cf7c3
shared/main: 00cf7c3
gitea/main: 493214f
origin/main: 493214f
```

This demonstrated that each remote has independent references.

## 12. Final verification

Compared the local branch hash:

```bash
git rev-parse main
```

Output:

```text
00cf7c34bed886fddea8b661a7752469dc418318
```

Compared the bare repository's advertised reference:

```bash
git ls-remote shared refs/heads/main
```

Output:

```text
00cf7c34bed886fddea8b661a7752469dc418318 refs/heads/main
```

Inspected the bare repository directly:

```bash
git --git-dir=../hello.git log -1 --oneline main
```

Output:

```text
00cf7c3 (HEAD -> main) Update README through shared repository
```

All three checks confirmed the same commit.

---

## Audit Questions and Answers

### 1. What is a bare repository?

A Git repository containing Git's internal database without a checked-out working tree.

### 2. What is the difference between a normal and bare repository?

A normal repository has a working tree and a Git database. A bare repository has the Git database directly at its root and no working tree.

### 3. How do you create a bare repository?

```bash
git clone --bare source-repository destination.git
```

### 4. Why are bare repositories useful?

They provide a central location where multiple working repositories can exchange commits without requiring a checked-out working tree.

### 5. Can you edit project files directly inside a bare repository?

Not through a normal checked-out working tree, because it has none. Changes should be made in a working repository and pushed to the bare repository.

### 6. What does `git --git-dir=hello.git` do?

It tells Git to use `hello.git` as the repository's Git directory, allowing Git commands to inspect it without changing the current directory.

### 7. What is the purpose of the `shared` remote?

It provides a convenient alias for the local bare repository.

### 8. Why did the first three pushes report `Everything up-to-date`?

Because the bare clone already contained those branches at the same commits as the original repository.

### 9. What happens when a new commit is pushed to a bare repository?

Git transfers any missing objects and updates the corresponding branch reference in the bare repository.

### 10. Does fetching automatically update the current branch?

No. Fetch updates remote-tracking references. A separate integration operation, such as merge or pull, is required.

### 11. What is the difference between `git fetch shared` and `git pull shared main`?

`git fetch shared` downloads changes and updates remote-tracking references.

`git pull shared main` fetches the specified branch and integrates it into the current branch.

### 12. Why was the second clone behind after the original repository pushed?

Because the second clone had not yet fetched the new commit from the bare repository.

### 13. Why did Git report that local `main` was ahead of `gitea/main`?

Because the local branch received a commit from `shared`, while the Gitea remote still had the previous commit.

### 14. Does updating one remote automatically update another?

No. Each remote has its own branch references. You must push or fetch explicitly.

### 15. How can you verify that a bare repository contains a particular commit?

Use:

```bash
git ls-remote shared refs/heads/main
```

You can also inspect it directly:

```bash
git --git-dir=../hello.git log -1 --oneline main
```

---

## Final State

The project now contains:

```text
Git/
├── documentation/
└── work/
    ├── hello/
    ├── cloned_hello/
    └── hello.git/
```

The original repository successfully pushed a new commit to the bare repository.

The second clone successfully fetched and integrated that commit.

The local branch and bare repository were independently verified to point to the same commit.

**Module 12 completed successfully.**
