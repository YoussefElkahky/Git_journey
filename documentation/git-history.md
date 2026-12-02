# Module 03 — Git History

## Objective

Learn how to inspect repository history, filter commits, and customize the output of `git log`.

Repository: `work/hello`

## 1. Inspect the complete history

```bash
git log
```

Displays the commit history in reverse chronological order, including:

- Full commit hash
- Author
- Author date
- Commit message

Our repository currently contains three commits:

```text
07c4a36 Add default name support
c2a6208 Add default name comment
b720c16 Add hello script with argument support
```

## 2. Display compact history

```bash
git log --oneline
```

Displays each commit on a single line, using an abbreviated hash and commit subject.

This is useful for quickly understanding the repository's development history.

## 3. Limit the number of commits

```bash
git log -n 2
```

Displays only the two most recent commits.

The `-n` option limits the number of commits shown.

## 4. Filter history by date

```bash
git log --since="5 minutes ago"
```

Displays commits whose author dates fall within the specified time range.

Another example:

```bash
git log --since="10 minutes ago"
```

In our exercise, both commands returned no output because the latest commit was older than the requested time window.

Other useful examples:

```bash
git log --since="yesterday"
git log --after="2026-12-01"
git log --until="2026-12-02"
```

Date filters help narrow down history when investigating recent development activity.

## 5. Customize the log output

Git allows us to define a custom output format using `--pretty=format:`.

Our command:

```bash
git log --pretty=format:"* %h %ad | %s %d [%an]" --date=short
```

Example output:

```text
* 07c4a36 2026-12-02 | Add default name support (HEAD -> main) [Youssef El-Kahky]
* c2a6208 2026-12-02 | Add default name comment [Youssef El-Kahky]
* b720c16 2026-12-02 | Add hello script with argument support [Youssef El-Kahky]
```

### Formatting placeholders

- `%h` — abbreviated commit hash.
- `%H` — full commit hash.
- `%ad` — author date.
- `%s` — commit subject.
- `%d` — ref decorations, such as branches and tags.
- `%an` — author name.
- `%ae` — author email.
- `%cn` — committer name.
- `%ce` — committer email.

### Date formatting

The `--date` option controls how date placeholders are displayed.

```bash
git log --date=short
```

Example:

```text
2026-12-02
```

Without this option, `%ad` uses Git's default author-date format.

## 6. `%h` vs `%H`

### `%h` — abbreviated object ID

A shorter representation of a commit's object ID.

Example:

```text
07c4a36
```

Useful for readable terminal output and quick references.

### `%H` — full object ID

The complete commit object ID.

In a SHA-1 repository, it contains 40 hexadecimal characters. In a SHA-256 repository, it contains 64.

Useful when an exact, unambiguous commit reference is needed.

### Important: Git abbreviations are dynamic

Git uses a sufficiently long abbreviation to uniquely identify an object in the repository.

The default abbreviation length is commonly seven characters, but Git can extend it when necessary.

You can configure the preferred abbreviation length:

```bash
git config core.abbrev 8
```

## 7. Important concepts

### Commit history is chronological

`git log` normally displays the newest commits first.

### Commit hashes identify snapshots

Each commit has an object ID that identifies that commit object.

### Git can filter and format history

The `git log` command is not limited to displaying everything. It supports:

- Limiting the number of commits.
- Filtering by date.
- Formatting output.
- Displaying abbreviated or full object IDs.

## 8. Commands practiced

```bash
git log
git log --oneline
git log -n 2
git log --since="5 minutes ago"
git log --since="10 minutes ago"
git log --pretty=format:"* %h %ad | %s %d [%an]"
git log --pretty=format:"* %h %ad | %s %d [%an]" --date=short
```

## 9. Completion checklist

- [x] Display complete commit history.
- [x] Display compact commit history.
- [x] Limit history to the latest two commits.
- [x] Filter commits by a relative time range.
- [x] Build a custom log format.
- [x] Format dates using `--date=short`.
- [x] Understand `%h` and `%H`.
- [x] Understand why abbreviated hashes can have different lengths.

**Module status: Completed.**
