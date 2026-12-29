---
published: true
---
# Git cheat sheet
An overview of my "most-copied" git commands.

## Setup

| Task                                   | Command                                                |
| -------------------------------------- | ------------------------------------------------------ |
| Set user name                          | `git config --global user.name "$firstname $lastname"` |
| Set user email                         | `git config --global user.email "$email"`              |
| Set name of default branch to "main"   | `git config --global init.defaultBranch main`          |
| Allow paths longer than 260 characters | `git config --global core.longpaths true`              |

## Branches

| Task                           | Command                                 |
| ------------------------------ | --------------------------------------- |
| Create branch and switch to it | `git switch -c $branch-name`            |
| Delete branch (safe)           | `git branch -d $branch_name`            |
| Delete branch (force)          | `git branch -D $branch_name`            |
| Delete branch (remote)         | `git push origin --delete $branch_name` |

## Commits

| Task                              | Command              |
| --------------------------------- | -------------------- |
| Change message of the last commit | `git commit --amend` |