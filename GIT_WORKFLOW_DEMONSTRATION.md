# Git Workflow Demonstration

This document provides comprehensive documentation on common Git operations: Add, Edit, Commit, Push, and Clone. Additionally, examples of branching are included.

## Table of Contents
1. [Add](#add)
2. [Edit](#edit)
3. [Commit](#commit)
4. [Push](#push)
5. [Clone](#clone)
6. [Branching](#branching)

---

## Add
To add files to staging, use the command:
```bash
git add <filename>
```
This command stages the specified file to be included in the next commit. To add all files in the directory, use:
```bash
git add .
```

## Edit
Editing a file can be done using any text editor. After making changes to a file, you need to stage it again using `git add`.

## Commit
After staging the changes, commit them using:
```bash
git commit -m "your commit message"
```
This command saves the changes to the local repository.

## Push
To upload your local commits to a remote repository, use:
```bash
git push origin <branch-name>
```
This pushes your commits to the specified branch in the remote repository.

## Clone
To create a copy of a repository in your local machine, use:
```bash
git clone <repository-url>
```
This command clones the latest version of the repository from the remote server.

## Branching
Branching allows you to work on different features or fixes simultaneously. To create a new branch:
```bash
git branch <branch-name>
```
To switch to that branch:
```bash
git checkout <branch-name>
```
To create and switch in one command:
```bash
git checkout -b <branch-name>
```
After making changes, you can merge the branch back into the main branch using:
```bash
git checkout main
```
```bash
git merge <branch-name>
```

---

End of Documentation.