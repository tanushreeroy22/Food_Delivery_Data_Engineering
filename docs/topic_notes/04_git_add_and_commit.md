# Git Add and Commit

## 1. What is Staging?

Staging means selecting changes that we want to include in our next commit.

Think of it as preparing files before saving a checkpoint.

## 2. What is git add?

`git add` selects changes and puts them into the staging area.

### Syntax

```bash
git add filename
```

Example:

```bash
git add README.md
```

This stages README.md.

### Stage all changes

```bash
git add .
```

This stages all changes in the current directory and its subdirectories.

## 3. What is a Commit?

A commit is a saved checkpoint of staged changes in the local Git repository.

### Syntax

```bash
git commit -m "Your commit message"
```

Example:

```bash
git commit -m "Initial project setup"
```

## 4. Difference Between git add and git commit

- `git add`: Selects changes for the next commit.
- `git commit`: Saves the staged changes in Git history.

## 5. Our First Project Workflow

```bash
git status
git add README.md docs/
git status
git commit -m "Initial project setup and Git documentation"
git status
```

## 6. Important Git Commands

| Command | Purpose |
|---|---|
| `git add filename` | Stage a particular file |
| `git add .` | Stage all changes in the current directory |
| `git status` | Check repository status |
| `git commit -m "message"` | Create a commit |

## 7. Common Mistakes

- Trying to commit without staging changes.
- Forgetting to check `git status`.
- Writing unclear commit messages.
- Assuming a commit automatically uploads files to GitHub.

## 8. Quick Revision Questions

1. What is staging?
2. What does `git add` do?
3. What is a commit?
4. What is the difference between add and commit?
5. Does committing automatically upload code to GitHub?

## One-line Summary

Git add selects changes, while Git commit saves those staged changes in the local repository.