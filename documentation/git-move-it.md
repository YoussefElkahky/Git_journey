# Module 07 — Move It

## Objective

Move the `hello.sh` script into a dedicated `lib/` directory, track the move with Git, and create a Makefile to execute the script.

## 1. Verify the repository

```bash
git status
git branch --show-current
ls -la
git log --oneline -3
```

Confirmed:
- Current branch: `main`
- Working tree: clean
- Original script: `hello.sh`
- Latest commit: `4829d63`

## 2. Create the library directory

```bash
mkdir lib
```

This creates a directory to organize reusable project files.

## 3. Move and stage the script

```bash
git mv hello.sh lib/hello.sh
git status
git diff --staged
```

Git reported:

```text
renamed: hello.sh -> lib/hello.sh
```

The staged diff showed:

```text
similarity index 100%
rename from hello.sh
rename to lib/hello.sh
```

**Important:** Git does not store a dedicated rename object. It detects renames by comparing file contents between snapshots.

## 4. Commit the move

```bash
git commit -m "Move hello script into lib directory"
```

Commit created:

```text
e783e59 Move hello script into lib directory
```

Verify:

```bash
git status
git log --oneline -3
git show --stat HEAD
```

The working tree was clean, and Git detected the rename with 100% similarity.

## 5. Create the Makefile

```make
TARGET="lib/hello.sh"
run:
	bash ${TARGET}
```

The command under `run:` must begin with a literal TAB character, not spaces.

Verify the TAB:

```bash
cat -A Makefile
```

Expected:

```text
TARGET="lib/hello.sh"$
run:$
^Ibash ${TARGET}$
```

## 6. Execute the Makefile

Check the installed Make version:

```bash
make --version
```

Run the target:

```bash
make run
```

Expected output:

```text
bash "lib/hello.sh"
Hello, World
```

Test the script with an argument:

```bash
bash lib/hello.sh Youssef
```

Expected:

```text
Hello, Youssef
```

## 7. Stage and commit the Makefile

```bash
git status
git diff
git add Makefile
git diff --staged
git commit -m "Add Makefile to run hello script"
```

Commit created:

```text
c6fea99 Add Makefile to run hello script
```

## 8. Verify the final repository

```bash
tree -a -I .git
git status
git log --oneline -4
```

Final structure:

```text
hello/
├── lib/
│   └── hello.sh
└── Makefile
```

Final status:

```text
On branch main
nothing to commit, working tree clean
```

## Concepts learned

- `git mv` moves a tracked file and stages the change.
- Git detects renames by comparing snapshots and file similarity.
- `git diff --staged` displays changes prepared for the next commit.
- A Makefile defines targets and the commands used to execute them.
- Make recipes require a TAB before each command.
- `make run` executes the `run` target.
- Untracked files do not appear in ordinary `git diff` output until staged.

## Audit questions

**1. Does Git store a rename as a special object?**

No. Git stores file snapshots and detects renames by comparing file contents across snapshots.

**2. What does `git mv` do?**

It moves or renames a file and stages the change in the index.

**3. Why did `git diff` show nothing when Makefile was untracked?**

Because ordinary `git diff` compares tracked working-tree changes against the index. Untracked files are not included.

**4. What does `git diff --staged` show?**

Changes staged in the index compared with the current commit.

**5. Why must a Makefile recipe start with a TAB?**

Make traditionally uses a TAB to distinguish recipe commands from Makefile syntax.

**6. What is a Make target?**

A named task, such as `run`, that Make executes when requested.

**7. What does `make run` do in this project?**

It executes `bash "lib/hello.sh"` through the `run` target.

## Result

Module 07 completed successfully.

Commits:
- `e783e59` — Move hello script into lib directory
- `c6fea99` — Add Makefile to run hello script

Working tree: clean.
