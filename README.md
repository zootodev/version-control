# Git Version Control Practice

## Project Overview
This project demonstrates my understanding and practical application of Git and GitHub for version control. It covers repository initialization, branching, committing changes, remote synchronization, pull requests, and merging.

## Tasks Completed

### 1. Repository Setup
- Initialized a new local Git repository.
- Created a `README.md` file.
- Staged and committed the initial project files.

**Commands used:**
```bash
git init
touch README.md
git add .
git commit -m "Initial commit"
```

### 2. Branching and Feature Work
- Created a dedicated feature branch.
- Added a `docs/notes.md` file containing explanations of Git concepts.
- Committed the changes made in the feature branch.
- Merged the feature branch back into the main branch.

**Commands used:**
```bash
git switch -c feature
mkdir docs
touch docs/notes.md
git add .
git commit -m "feat: added new notes.md file"
git switch master
git branch -m main
git merge feature
```

### 3. Remote Synchronization
- Created a new repository on GitHub.
- Connected the local repository to GitHub using a remote named `origin`.
- Pushed local commits and branches to GitHub.
- Configured upstream tracking to synchronize local and remote branches.

**Commands used:**
```bash
git remote add origin https://github.com/zootodev/version-control.git
git push -u origin main
```

### 4. Pull Request Workflow
- Created a second feature branch.
- Made additional changes and committed them.
- Pushed the branch to GitHub.
- Opened a Pull Request on GitHub.
- Provided a description of the changes.
- Reviewed and completed the merge on GitHub.

### 5. Documentation
Documented the Git workflow and commands used throughout the exercise.

The `docs/notes.md` file explains:
- Branching
- Remote repositories
- Pull requests
- Merging

### 6. Capturing Artifacts
Created a `screenshots/` directory to store screenshots showing evidence of the completed tasks, including:

- Git commit history (`git log`).
- Local and remote branches (`git branch`).
- Successful push to GitHub.
- Merged Pull Request on GitHub.

## Git Commands Reference

| Command | Purpose |
|---|---|
| `git init` | Initializes a repository. |
| `git status` | Displays the working tree status. |
| `git add .` | Stages changes. |
| `git commit -m "message"` | Saves changes to the repository history. |
| `git branch` | Lists local branches. |
| `git switch -c branch-name` | Creates and switches to a branch. |
| `git merge branch-name` | Merges another branch into the current branch. |
| `git push` | Uploads commits to a remote repository. |
| `git log` | Displays commit history. |

## What I Learned

Through this exercise, I gained practical experience using Git for version control and GitHub for remote repository management and collaboration.

I learned how to organize development work using branches, track changes through commits, synchronize local and remote repositories, and collaborate through Pull Requests.

## Author
Ifeoluwani Olufunmilayo

**Tools Used:** Git, GitHub, Linux Terminal (Ubuntu/WSL)

