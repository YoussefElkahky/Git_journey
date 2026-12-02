# Module 02: Git Commits

## 1. Objective

Understand Git repository initialization, file tracking, the working directory, staging area, and commit history. Practice creating multiple atomic commits from changes to the same file.

## 2. Repository Initialization

Created the `hello` directory inside the `work` directory and initialized a Git repository.

**Commands:**

```bash
mkdir hello
cd hello
echo "Hello, World" > hello.sh
git init
```

Git initialized an empty repository and created the hidden `.git` directory.

The initial branch was renamed from `master` to `main`:

```bash
git branch -m main
```

## 3. Understanding Untracked Files

After initialization, I executed:

```bash
git status
```

Git displayed `hello.sh` under Untracked files.

This demonstrated that `git init` creates the repository structure but does not automatically track existing files.

Files must be explicitly added to the staging area using `git add`.

## 4. First Commit

Updated `hello.sh` with argument support:

```bash
#!/bin/bash
echo "Hello, $1"
```

Inspected the changes:

```bash
git status
git diff
```

Staged and inspected the file:

```bash
git add hello.sh
git diff --staged
```

Created the first commit:

```bash
git commit -m "Add hello script with argument support"
```

**Commit:** `b720c16`

## 5. Creating Separate Commits

The next exercise required splitting two changes into separate commits.

### Commit 2: Add Default Name Comment

Updated the script:

```bash
#!/bin/bash
# Default is "World"
echo "Hello, $1"
```

Reviewed and staged the change:

```bash
git diff
git add hello.sh
git diff --staged
```

Committed:

```bash
git commit -m "Add default name comment"
```

**Commit:** `c2a6208`

### Commit 3: Add Default Name Support

Updated the script again:

```bash
#!/bin/bash
# Default is "World"
name=${1:-"World"}
echo "Hello, $name"
```

Reviewed, staged, and committed:

```bash
git diff
git add hello.sh
git diff --staged
git commit -m "Add default name support"
```

**Commit:** `07c4a36`

## 6. Inspecting Commit History

Executed:

```bash
git log --oneline
```

Output:

```text
07c4a36 (HEAD -> main) Add default name support
c2a6208 Add default name comment
b720c16 Add hello script with argument support
```

Verified the final file and repository status:

```bash
cat hello.sh
git status
```

The working tree was clean.

## 7. Concepts Learned

- `git init`: Initializes a Git repository.
- `git status`: Displays the current repository state.
- `git add`: Records changes in the staging area.
- `git diff`: Displays unstaged changes.
- `git diff --staged`: Displays staged changes.
- `git commit`: Creates a snapshot in repository history.
- `git log`: Displays commit history.
- Atomic commits: Separating logically different changes into individual commits.

## 8. Challenges and Lessons Learned

The main learning point was understanding that Git separates editing, staging, and committing into distinct operations.

I also learned why reviewing staged changes before committing is important: it ensures that each commit contains exactly the intended modifications.

## 9. Final Result

Successfully initialized the `hello` repository, created three commits, renamed the default branch to `main`, and verified that the working tree was clean.
