# Git Commands

Git commands are used to manage version control, track changes, manage branches, synchronize repositories, and collaborate with other developers.

This documentation covers commonly used Git commands with practical examples to help developers manage repositories and maintain an organized development workflow.

## Table of Contents

1. [Repository Commands](#1-repository-commands)
   - [Initialize a Repository](#11-initialize-a-repository)
   - [Clone a Repository](#12-clone-a-repository)
2. [Status and Inspection Commands](#2-status-and-inspection-commands)
   - [Check Repository Status](#21-check-repository-status)
   - [View Commit History](#22-view-commit-history)
   - [View Changes](#23-view-changes)
3. [Staging and Commit Commands](#3-staging-and-commit-commands)
   - [Stage Changes](#31-stage-changes)
   - [Commit Changes](#32-commit-changes)
   - [Amend the Last Commit](#33-amend-the-last-commit)
4. [Branch Commands](#4-branch-commands)
   - [List Branches](#41-list-branches)
   - [Create a Branch](#42-create-a-branch)
   - [Switch Branches](#43-switch-branches)
   - [Rename a Branch](#44-rename-a-branch)
   - [Delete a Branch](#45-delete-a-branch)
5. [Merge and Rebase Commands](#5-merge-and-rebase-commands)
   - [Merge Branches](#51-merge-branches)
   - [Rebase Branches](#52-rebase-branches)
   - [Abort Merge or Rebase](#53-abort-merge-or-rebase)
6. [Remote Repository Commands](#6-remote-repository-commands)
   - [View Remote Repositories](#61-view-remote-repositories)
   - [Add a Remote Repository](#62-add-a-remote-repository)
   - [Fetch Changes](#63-fetch-changes)
   - [Pull Changes](#64-pull-changes)
   - [Push Changes](#65-push-changes)
7. [Undo and Recovery Commands](#7-undo-and-recovery-commands)
   - [Restore Files](#71-restore-files)
   - [Reset Changes](#72-reset-changes)
   - [Revert a Commit](#73-revert-a-commit)
   - [Stash Changes](#74-stash-changes)
8. [Tag Commands](#8-tag-commands)
9. [Useful Git Commands](#9-useful-git-commands)
10. [References](#10-references)

---

## 1. Repository Commands

Repository commands are used to create a local Git repository or copy an existing repository to your local machine.

### 1.1 Initialize a Repository

Initialize a new Git repository in the current directory.

```bash
git init
```

This creates a `.git` directory that stores the repository's version control data.

### 1.2 Clone a Repository

Clone an existing remote repository to your local machine.

```bash
git clone <repository-url>
```

Example:

```bash
git clone https://github.com/username/repository.git
```

This downloads the repository and its history into a new local directory.

---

## 2. Status and Inspection Commands

These commands help inspect the repository state, commit history, and changes.

### 2.1 Check Repository Status

```bash
git status
```

Displays the current branch, staged changes, unstaged changes, and untracked files.

### 2.2 View Commit History

View the commit history.

```bash
git log
```

View a compact commit history.

```bash
git log --oneline
```

View the commit history with branch and tag information.

```bash
git log --oneline --graph --all
```

### 2.3 View Changes

View unstaged changes.

```bash
git diff
```

View staged changes.

```bash
git diff --staged
```

Compare two branches.

```bash
git diff branch1 branch2
```

Compare two commits.

```bash
git diff commit1 commit2
```

---

## 3. Staging and Commit Commands

These commands are used to prepare changes and save them in the repository's commit history.

### 3.1 Stage Changes

Stage a specific file.

```bash
git add file-name
```

Stage multiple files.

```bash
git add file1 file2
```

Stage all changes in the current directory and its subdirectories.

```bash
git add .
```

Stage all tracked file modifications and deletions, regardless of the current directory.

```bash
git add -u
```

### 3.2 Commit Changes

Commit staged changes with a descriptive message.

```bash
git commit -m "commit message"
```

Example:

```bash
git commit -m "feat: add user authentication"
```

### 3.3 Amend the Last Commit

Modify the previous commit by including staged changes and/or updating its commit message.

```bash
git commit --amend
```

Update the previous commit message.

```bash
git commit --amend -m "updated commit message"
```

> Avoid amending commits that have already been shared with others unless the team agrees, because it rewrites commit history.

---

## 4. Branch Commands

Branch commands allow developers to create, manage, switch between, and delete branches.

### 4.1 List Branches

List local branches.

```bash
git branch
```

List local and remote-tracking branches.

```bash
git branch -a
```

### 4.2 Create a Branch

Create a new branch.

```bash
git branch branch-name
```

Create a branch and switch to it immediately.

```bash
git switch -c branch-name
```

### 4.3 Switch Branches

Switch to an existing branch.

```bash
git switch branch-name
```

### 4.4 Rename a Branch

Rename the current branch.

```bash
git branch -m new-branch-name
```

Rename a specific local branch.

```bash
git branch -m old-branch-name new-branch-name
```

### 4.5 Delete a Branch

Delete a merged local branch.

```bash
git branch -d branch-name
```

Force delete a local branch.

```bash
git branch -D branch-name
```

> Use force deletion carefully because it may delete a branch containing unmerged work.

---

## 5. Merge and Rebase Commands

Merge and rebase are used to integrate changes from one branch into another.

### 5.1 Merge Branches

Merge another branch into the current branch.

```bash
git merge branch-name
```

Example:

```bash
git switch development
git merge feature/authentication
```

This integrates the changes from `feature/authentication` into `development`.

### 5.2 Rebase Branches

Rebase the current branch onto another branch.

```bash
git rebase branch-name
```

Example:

```bash
git switch feature/authentication
git rebase development
```

This reapplies the commits of the current branch on top of the specified branch.

> Rebase rewrites commit history. Avoid rebasing shared branches unless the team agrees.

### 5.3 Abort Merge or Rebase

Abort an ongoing merge.

```bash
git merge --abort
```

Abort an ongoing rebase.

```bash
git rebase --abort
```

These commands cancel the ongoing operation and attempt to restore the state from before it started.

---

## 6. Remote Repository Commands

Remote commands are used to connect local repositories with remote repositories and synchronize changes.

### 6.1 View Remote Repositories

View remote repository names.

```bash
git remote
```

View remote repository names and URLs.

```bash
git remote -v
```

### 6.2 Add a Remote Repository

Add a remote repository.

```bash
git remote add origin <repository-url>
```

Example:

```bash
git remote add origin https://github.com/username/repository.git
```

### 6.3 Fetch Changes

Fetch changes from a remote repository without integrating them into the current branch.

```bash
git fetch
```

Fetch changes from a specific remote.

```bash
git fetch origin
```

Fetch changes from a specific remote branch.

```bash
git fetch origin branch-name
```

### 6.4 Pull Changes

Pull changes from a remote repository and integrate them into the current branch.

```bash
git pull
```

Pull changes from a specific remote branch.

```bash
git pull origin branch-name
```

Pull changes using rebase instead of merge.

```bash
git pull --rebase
```

### 6.5 Push Changes

Push the current branch to a remote repository.

```bash
git push
```

Push a specific branch.

```bash
git push origin branch-name
```

Push a local branch and set its upstream branch.

```bash
git push -u origin branch-name
```

The `-u` option sets the upstream relationship, allowing future pushes and pulls to use the configured remote branch automatically.

Delete a remote branch.

```bash
git push origin --delete branch-name
```

---

## 7. Undo and Recovery Commands

These commands help restore files, undo commits, and temporarily save changes.

### 7.1 Restore Files

Discard unstaged changes in a specific file.

```bash
git restore file-name
```

Restore all unstaged changes in the working directory.

```bash
git restore .
```

Restore a file from the staging area to the working directory without removing it from staging.

```bash
git restore --worktree file-name
```

Unstage a file while keeping its changes in the working directory.

```bash
git restore --staged file-name
```

### 7.2 Reset Changes

Reset the current branch to a previous commit.

```bash
git reset --soft commit-hash
```

<text>This keeps changes staged.</text>

```bash
git reset --mixed commit-hash
```

<text>This keeps changes in the working directory but unstages them. `--mixed` is the default mode.</text>

```bash
git reset --hard commit-hash
```

<text>This resets the branch, staging area, and working directory to the specified commit, discarding tracked changes beyond that point.</text>

> `git reset --hard` can permanently discard uncommitted changes. Use it carefully.

### 7.3 Revert a Commit

Create a new commit that reverses the changes introduced by a previous commit.

```bash
git revert commit-hash
```

Revert the latest commit.

```bash
git revert HEAD
```

Unlike `git reset`, `git revert` preserves the existing commit history by creating a new commit.

### 7.4 Stash Changes

Temporarily save uncommitted changes.

```bash
git stash
```

Save changes with a descriptive message.

```bash
git stash push -m "work in progress"
```

Include untracked files in the stash.

```bash
git stash -u
```

List saved stashes.

```bash
git stash list
```

Apply the most recent stash without removing it.

```bash
git stash apply
```

Apply the most recent stash and remove it from the stash list.

```bash
git stash pop
```

Apply a specific stash.

```bash
git stash apply stash@{1}
```

Delete the most recent stash.

```bash
git stash drop
```

Delete all stashes.

```bash
git stash clear
```

> `git stash clear` permanently removes all stored stashes. Use it carefully.

---

## 8. Tag Commands

Tags are used to mark specific commits, commonly for releases or version milestones.

List tags.

```bash
git tag
```

Create a lightweight tag.

```bash
git tag v1.0.0
```

Create an annotated tag.

```bash
git tag -a v1.0.0 -m "Release version 1.0.0"
```

Show tag details.

```bash
git show v1.0.0
```

Delete a local tag.

```bash
git tag -d v1.0.0
```

Push a specific tag to a remote repository.

```bash
git push origin v1.0.0
```

Push all local tags.

```bash
git push origin --tags
```

Delete a remote tag.

```bash
git push origin --delete v1.0.0
```

---

## 9. Useful Git Commands

| Command                          | Description                                                   |
| -------------------------------- | ------------------------------------------------------------- |
| `git status`                     | Check repository status                                       |
| `git log --oneline`              | View compact commit history                                   |
| `git diff`                       | View unstaged changes                                         |
| `git diff --staged`              | View staged changes                                           |
| `git branch`                     | List local branches                                           |
| `git branch -a`                  | List local and remote-tracking branches                       |
| `git switch branch-name`         | Switch to a branch                                            |
| `git switch -c branch-name`      | Create and switch to a branch                                 |
| `git add .`                      | Stage changes in the current directory and its subdirectories |
| `git commit -m "message"`        | Commit staged changes                                         |
| `git fetch`                      | Fetch remote changes                                          |
| `git pull`                       | Fetch and integrate remote changes                            |
| `git push`                       | Push local commits to a remote repository                     |
| `git merge branch-name`          | Merge another branch                                          |
| `git rebase branch-name`         | Rebase the current branch                                     |
| `git restore file-name`          | Discard unstaged changes in a file                            |
| `git restore --staged file-name` | Unstage a file                                                |
| `git reset --soft commit-hash`   | Reset the branch while keeping changes staged                 |
| `git reset commit-hash`          | Reset the branch while keeping changes unstaged               |
| `git reset --hard commit-hash`   | Reset and discard tracked changes                             |
| `git revert commit-hash`         | Revert a commit                                               |
| `git stash`                      | Temporarily save changes                                      |
| `git tag`                        | List tags                                                     |

---

## 10. References

- [Git Documentation](https://git-scm.com/docs)
- [Git Reference](https://git-scm.com/docs/git)
- [Git Book](https://git-scm.com/book/en/v2)

---

**Parent Documentation:** [Git & Version Control](../README.md) | [Engineering Handbook](../../README.md)
