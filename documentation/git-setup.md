# Module 01: Git Setup

## 1. Objective

The objective of this module was to prepare the local development environment for the Git project by verifying the Git installation, inspecting and configuring the global Git identity, and creating the required project directory structure.

## 2. Git Installation Verification

First, I verified that Git was installed and accessible from the terminal.

**Commands used:**

```bash
git --version
which git
```

**Results:**

- Git Version: `2.53.0`
- Git Installation Path: `/usr/bin/git`

Git was already installed on the Kali Linux environment, so no additional installation was required.

## 3. Git Configuration

I inspected the existing Git configuration to identify the configured username, email, and credential helper.

**Command used:**

```bash
git config --list --show-origin
```

**Existing configuration:**

```text
file:/home/deadcode/.gitconfig
credential.helper=store

file:/home/deadcode/.gitconfig
user.email=youssefelkahkyy@gmail.com

file:/home/deadcode/.gitconfig
user.name=Youssef El-Kahky
```

The configuration was already present in the global Git configuration file located at:

`/home/deadcode/.gitconfig`

To verify the identity settings individually, I executed:

```bash
git config --global user.name
git config --global user.email
```

**Configured identity:**

- Username: `Youssef El-Kahky`
- Email: `youssefelkahkyy@gmail.com`

No changes to the global identity configuration were necessary.

### Understanding the configuration

- `user.name`: Specifies the author's name recorded in Git commits.
- `user.email`: Specifies the author's email recorded in Git commits.
- `credential.helper=store`: Configures Git to store credentials using the plaintext store helper.

## 4. Project Directory Structure

I navigated to the NextEra Modules directory and created the required project structure.

**Commands used:**

```bash
cd /mnt/workshop/NextEra/Modules/

mkdir -p Git/work
mkdir -p Git/documentation
```

The resulting structure was:

```text
Git/
├── documentation/
└── work/
```

### Difference between mkdir and mkdir -p

- `mkdir`: Creates a directory. It fails if a required parent directory does not exist or if the target directory already exists.
- `mkdir -p`: Creates the target directory and any missing parent directories. It also does not return an error if the target directory already exists.

## 5. Challenges and Solutions

### Challenge 1: Incorrect mkdir help option

I initially executed:

```bash
mkdir -h
```

The command returned an error because `-h` is not a supported help option for `mkdir`.

**Solution:**

The correct command to display the available options is:

```bash
mkdir --help
```

### Challenge 2: Directory naming inconsistency

I initially created a lowercase directory named `git` and subsequently created the intended uppercase directory named `Git`.

Since Linux filesystems are case-sensitive, `git` and `Git` were treated as two separate directories.

**Solution:**

I removed the accidental lowercase directory:

```bash
rm -r git
```

The final project structure was verified using:

```bash
tree Git
```

**Verified output:**

```text
Git
├── documentation
└── work

3 directories, 0 files
```

## 6. Lessons Learned

1. How to verify a Git installation and identify its executable location.
2. How to inspect global Git configuration and identify the source of each setting.
3. The importance of configuring Git author identity before creating commits.
4. The difference between `mkdir` and `mkdir -p`.
5. Linux filesystem case sensitivity and its impact on directory naming.
6. How to inspect directory structures using the `tree` command.

## 7. Conclusion

The Git environment was successfully verified and prepared. Git version `2.53.0` is installed, the global author identity is configured, and the required `Git/work` and `Git/documentation` directories have been created.

The environment is ready for the next module: Git Commits.
