# What is Git ?
Git is a popular version control system. It was created by Linus Torvalds in 2005, and has been maintained by Junio Hamano since then.

It is used for:

* Tracking code changes
* Tracking who made changes
* Coding collaboration

# What does git do ?
* Manage projects with Repositories
* Clone a project to work on a local copy
* Control and track changes with Staging and Committing
* Branch and Merge to allow for work on different parts and versions of a project
* Pull the latest version of the project to a local copy
* Push local updates to the main project

# Working with Git 
* Initialize Git on a folder, making it a Repository
* Git now creates a hidden folder to keep track of changes in that folder
* When a file is changed, added or deleted, it is considered modified
* You select the modified files you want to Stage
* The Staged files are Committed, which prompts Git to store a permanent snapshot of the files
* Git allows you to see the full history of every commit.
* You can revert back to any previous commit.
* Git does not store a separate copy of every file in every commit, but keeps track of changes made in each commit!

# Git branches
## **Branch Creation** 
While working in a Git repository, you may want to work on new features or changes without disturbing the current state. In this case, you create a separate branch from the current state. This allows you to add new features or make changes without altering the current working directory.

**Command Example**:

```
git branch new-feature
```

## Parallel Development
If multiple developers are working on a project or different features need to be worked on simultaneously, you can create a separate branch for each developer or feature. This supports parallel development processes and prevents conflicts.

**Command Example**:

```
git branch new-feature
```


## Version Control
Each branch represents a specific state of the project. These states could be when a specific feature is added or a particular bug is fixed. Branch names typically describe this state explicitly, so branches can represent past versions of the project.

**Command Example**:

```
git branch bug-fix
```

## Branch Merging
Merging changes made in different branches is a powerful feature of Git. When a feature is developed or a bug is fixed, the changes from the respective branch are merged into the main branch (usually `master`). This consolidates different parts of the project to keep it up to date.

**Command Example**:

```
git merge new-feature
```

## Deleting or Merging Branches
If a branch is no longer needed or has served its purpose, it can be deleted. Additionally, after a branch's changes have been merged into another branch, the branch may become unnecessary and can be safely deleted.

**Command Example (Deleting a Branch)**:
```
git branch -d new-feature
```

### Git branches are an essential tool for managing and organizing a project. When used correctly, they support parallel development processes, facilitate tracking and management of changes, and help keep the project organized.
