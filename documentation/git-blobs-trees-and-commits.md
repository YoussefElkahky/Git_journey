# Module 08 — Blobs, Trees and Commits

## Objective

Explore Git's internal object database and understand how commits, trees, and blobs combine to represent a repository snapshot.

## 1. Inspect the Git directory

```bash
ls -la .git
ls -la .git/objects
```

Important entries:

- `objects/`: Stores Git objects.
- `refs/`: Stores references such as branches and tags.
- `HEAD`: Identifies the current checkout.
- `index`: Git's staging area.
- `config`: Repository configuration.
- `logs/`: Reference history.
- `hooks/`: Scripts triggered by Git events.
- `packed-refs`: Packed references.
- `ORIG_HEAD`: Saved previous HEAD position for certain operations.

The object database uses two-character directory prefixes derived from object hashes. The remaining characters identify the object file.

## 2. Inspect the latest commit

```bash
git rev-parse HEAD
git cat-file -t HEAD
git cat-file -p HEAD
```

Latest commit:

```text
c6fea999cd006f4aa2590d0f9d6c177d5b6faea6
```

Object type:

```text
commit
```

Commit contents:

```text
tree dfcb2557ecd29338829831c1f358089c34efd5eb
parent e783e59d353af7d974690013310208ecc17f499a
author Youssef El-Kahky
committer Youssef El-Kahky

Add Makefile to run hello script
```

A commit points to a tree representing its snapshot and references its parent commit.

## 3. Inspect the root tree

```bash
git cat-file -t dfcb2557ecd29338829831c1f358089c34efd5eb
git cat-file -p dfcb2557ecd29338829831c1f358089c34efd5eb
git ls-tree HEAD
git ls-tree -r HEAD
```

Root tree:

```text
100644 blob a162cf288f850233d6d01bf6d26ef25a6a0c440c    Makefile
040000 tree b82629a8e26c076ec2f24698b2eab7315538f228    lib
```

Recursive listing:

```text
100644 blob a162cf288f850233d6d01bf6d26ef25a6a0c440c    Makefile
100644 blob e8aa99c39391a635e2f4d10685e73fc22fa9a262    lib/hello.sh
```

Tree entries contain:
- Mode
- Object type
- Object hash
- Entry name

## 4. Inspect the lib tree

```bash
git ls-tree HEAD:lib
```

Result:

```text
100644 blob e8aa99c39391a635e2f4d10685e73fc22fa9a262    hello.sh
```

Display committed file contents:

```bash
git show HEAD:lib/hello.sh
git show HEAD:Makefile
```

`git show COMMIT:path` retrieves a file from a particular commit without changing the working tree.

## 5. Inspect blob objects

```bash
git cat-file -t a162cf288f850233d6d01bf6d26ef25a6a0c440c
git cat-file -t e8aa99c39391a635e2f4d10685e73fc22fa9a262
```

Both returned:

```text
blob
```

Display their contents:

```bash
git cat-file -p a162cf288f850233d6d01bf6d26ef25a6a0c440c
git cat-file -p e8aa99c39391a635e2f4d10685e73fc22fa9a262
```

This confirmed that blob objects contain file contents.

## 6. Verify object hashes

```bash
git hash-object Makefile
git hash-object lib/hello.sh
```

Results:

```text
a162cf288f850233d6d01bf6d26ef25a6a0c440c
e8aa99c39391a635e2f4d10685e73fc22fa9a262
```

Both matched their corresponding tree entries.

## 7. Prove that filenames don't determine blob identity

Copy the script to a temporary path:

```bash
cp lib/hello.sh /tmp/hello-copy.sh
git hash-object /tmp/hello-copy.sh
rm /tmp/hello-copy.sh
```

The temporary copy produced:

```text
e8aa99c39391a635e2f4d10685e73fc22fa9a262
```

This matched the original script's hash.

**Conclusion:** Git identifies blob objects by their content, not by their filenames or filesystem paths.

Git hashes objects using their type, content length, and content, with a header and separator included in the hash input.

## Concepts learned

- A commit references a tree and its parent commit(s).
- A tree represents a directory and references blobs or other trees.
- A blob stores file contents without its filename.
- `git cat-file -t` identifies an object type.
- `git cat-file -p` displays an object's contents.
- `git ls-tree` lists tree entries.
- `git hash-object` calculates an object's hash.
- `git show COMMIT:path` retrieves historical file contents.
- Git uses content-addressed object storage.

## Audit questions

**1. What are the three fundamental Git objects?**

Blob, tree, and commit.

**2. What does a blob store?**

The contents of a file, without its filename or directory path.

**3. What does a tree store?**

Directory entries, including names, modes, object types, and object hashes.

**4. What does a commit reference?**

A tree representing the snapshot, parent commit(s), author and committer metadata, timestamps, and a commit message.

**5. Why did the copied script produce the same hash?**

Because its contents were identical. Git blob identity is content-based, not path-based.

**6. Does a tree store the actual contents of a file?**

No. It stores a reference to the blob containing those contents.

**7. What is the difference between `git cat-file -t` and `git cat-file -p`?**

The first identifies the object type; the second displays its contents.

**8. What is content-addressed storage?**

A storage model in which an object's identifier is derived from its contents and object representation.

## Result

Module 08 completed successfully.

Verified object types:
- Commit: `c6fea999...`
- Root tree: `dfcb2557...`
- Library tree: `b82629a8...`
- Makefile blob: `a162cf28...`
- hello.sh blob: `e8aa99c3...`
