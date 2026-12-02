# Module 11 — Local and Remote Repositories

## Objective

Understand how local and remote Git repositories communicate, including cloning, inspecting remotes, fetching, pulling, tracking branches, and pushing changes to a hosted repository.

## Environment

- Original repository: `work/hello`
- Local clone: `work/cloned_hello`
- Original local remote alias: `origin`
- Hosted Gitea remote alias: `gitea`
- Git version: 2.53.0

---

## 1. Clone a local repository

Command:

```bash
git clone hello cloned_hello
```

This created a new repository named `cloned_hello` using the existing `hello` repository as its source.

Git automatically configured a remote named `origin`.

Verify:

```bash
git remote -v
```

Initially:

```text
origin  /mnt/workshop/NextEra/Modules/Git/work/hello (fetch)
origin  /mnt/workshop/NextEra/Modules/Git/work/hello (push)
```

### Important concepts

- A clone is an independent local repository.
- The original repository is not modified by cloning.
- `origin` is only the conventional default remote name; it is not a special Git keyword.
- The clone contains repository history and remote-tracking references.

## 2. Inspect remote repositories

Commands:

```bash
git remote
git remote -v
git remote show origin
git branch
git branch -r
git branch -a
```

The original `origin` remote contained these remote-tracking branches:

```text
origin/backup/pre-rebase-greet
origin/greet
origin/main
```

Only `main` initially existed as a local branch.

### Important concepts

- `git remote` lists configured remote names.
- `git remote -v` displays fetch and push URLs.
- `git branch` lists local branches.
- `git branch -r` lists remote-tracking branches.
- `git branch -a` lists both.

A remote-tracking branch is a local reference representing the last known state of a branch on a remote repository.

## 3. Create a change in the original repository

In the original repository:

```bash
cd /mnt/workshop/NextEra/Modules/Git/work/hello
```

Updated `README.md`:

```text
This is the Hello World example from the git project. (changed in the original)
```

Committed the change:

```bash
git add README.md
git commit -m "Update README in original repository"
```

Created commit:

```text
493214f Update README in original repository
```

The clone did not automatically receive this commit.

## 4. Fetch changes from the remote

In the clone:

```bash
git fetch origin
```

Output:

```text
b9740ef..493214f  main -> origin/main
```

Git downloaded the new commit and updated `origin/main`.

The local `main` branch remained at its previous commit until integration.

Verified the difference:

```bash
git log main..origin/main --oneline
```

This displayed the commit available on the remote-tracking branch but not yet on local `main`.

### Important concepts

`git fetch`:

- Downloads new objects and references.
- Updates remote-tracking branches.
- Does not automatically merge changes into the current local branch.
- Does not directly modify the working tree.

## 5. Pull changes

Executed:

```bash
git pull
```

Output:

```text
Updating b9740ef..493214f
Fast-forward
 README.md | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

Git integrated the fetched change into local `main` using a fast-forward.

Verified synchronization:

```bash
git diff main origin/main
git log main..origin/main
```

Both commands returned no output.

### Important concepts

`git pull` performs two operations:

1. Fetch changes from the configured upstream.
2. Integrate them into the current branch.

By default, integration generally uses merge, although Git can be configured to use rebase.

A fast-forward occurs when the current branch can move forward to the incoming commit without creating a merge commit.

## 6. Create a local tracking branch

The clone initially had remote-tracking branch `origin/greet`, but no local `greet` branch.

Created the local branch:

```bash
git switch --track origin/greet
```

Git reported:

```text
branch 'greet' set up to track 'origin/greet'.
Switched to a new branch 'greet'
```

Verified:

```bash
git branch -vv
```

Initially:

```text
* greet b9740ef [origin/greet] Use reusable greeter in hello script
  main  493214f [origin/main] Update README in original repository
```

The local `greet` branch now tracked `origin/greet`.

Running the same creation command again produced:

```text
fatal: a branch named 'greet' already exists
```

This was expected because the local branch had already been created. To switch to an existing branch:

```bash
git switch greet
```

## 7. Add Gitea as another remote

The existing `origin` pointed to the original local repository. It was preserved.

Added Gitea using a separate remote name:

```bash
git remote add gitea https://01.nexteraeducation.net/git/yelkahky/git.git
```

Verified:

```bash
git remote -v
```

The configuration contained two remotes:

- `origin`: original local repository.
- `gitea`: hosted Gitea repository.

### Important concepts

A repository can have multiple remotes.

Each remote has a name and one or more URLs. The remote name is a local alias used in Git commands.

Using `gitea` instead of replacing `origin` allowed both repositories to remain accessible.

## 8. Verify the Gitea connection

Command:

```bash
git ls-remote gitea
```

It returned no output and no error because the new Gitea repository was empty.

This was consistent with a successful connection to a repository without advertised references.

## 9. Push local branches to Gitea

Inspected branches:

```bash
git branch -vv
```

Before pushing:

```text
* greet b9740ef [origin/greet] Use reusable greeter in hello script
  main  493214f [origin/main] Update README in original repository
```

Pushed `main`:

```bash
git push -u gitea main
```

Pushed `greet`:

```bash
git push -u gitea greet
```

Both branches were created successfully on Gitea.

### Important concepts

- `git push` publishes commits and branch references to a remote.
- `-u` is short for `--set-upstream`.
- Upstream tracking connects a local branch to its corresponding remote branch.
- Future pushes and pulls can use the configured upstream without specifying it every time.

The upstream configurations changed from `origin` to `gitea`.

## 10. Verify the remote branches

Command:

```bash
git ls-remote --heads gitea
```

Verified output:

```text
b9740ef1104fb619f4f6e1b372d4749c93616811 refs/heads/greet
493214f35ea7962197031ace6b0a65e6031aed3c refs/heads/main
```

Verified upstream tracking:

```bash
git branch -vv
```

Output:

```text
* greet b9740ef [gitea/greet] Use reusable greeter in hello script
  main  493214f [gitea/main] Update README in original repository
```

Verified working tree:

```bash
git status
```

Output:

```text
On branch greet
Your branch is up to date with 'gitea/greet'.

nothing to commit, working tree clean
```

### Server-side message observed

During both initial pushes, Gitea printed a server-side error resembling:

```text
remote: fatal: ambiguous argument '0000000000000000000000000000000000000000 ... refs/heads/main..'
```

Despite this message, both branch updates succeeded and were independently verified with `git ls-remote --heads gitea`.

The message may originate from a server-side hook or integration attempting to inspect a newly created branch's change range. It did not prevent the push from succeeding.

---

## Audit Questions and Answers

### 1. What is a remote repository?

A remote is another Git repository that a local repository can communicate with to exchange commits and references.

### 2. Is `origin` a special Git keyword?

No. It is simply the conventional default name assigned to the remote when cloning.

### 3. What is the difference between `git fetch` and `git pull`?

`fetch` downloads remote changes and updates remote-tracking references without integrating them into the current local branch.

`pull` fetches and then integrates the changes into the current branch.

### 4. Does fetching modify my working directory?

Normally, no. Fetch updates repository objects and references, not the checked-out files.

### 5. What is a remote-tracking branch?

It is a local reference representing the last known state of a branch on a remote, such as `origin/main` or `gitea/greet`.

### 6. What does `git switch --track origin/greet` do?

It creates a local branch named `greet`, switches to it, and configures it to track `origin/greet`.

### 7. What does `git push -u gitea main` do?

It pushes local `main` to the remote branch `gitea/main` and configures local `main` to track that remote branch.

### 8. Can one local repository have multiple remotes?

Yes. This project has both `origin` and `gitea`.

### 9. What is a fast-forward update?

It is an update where Git can move a branch pointer forward to a descendant commit without creating a merge commit.

### 10. Why did we use a different remote name for Gitea?

Because `origin` already pointed to the original local repository. A separate name preserved access to both repositories.

### 11. Does pushing a branch automatically push every local branch?

No. A normal push such as `git push gitea main` pushes the specified branch, not every local branch.

### 12. How can I verify which branches exist on a remote?

Use:

```bash
git ls-remote --heads gitea
```

### 13. What does an upstream branch provide?

It tells Git which remote branch a local branch is associated with, simplifying future push and pull operations.

### 14. Did the Gitea error mean that the push failed?

No. The server printed a hook-related error, but both branch references were successfully created and verified afterward.

---

## Final State

The project now has:

- An original local repository.
- A separate local clone.
- A local remote named `origin`.
- A hosted Gitea remote named `gitea`.
- Local branches `main` and `greet`.
- Both branches published to Gitea.
- Both local branches configured to track their Gitea counterparts.
- A clean working tree on `greet`.

**Module 11 completed successfully.**
