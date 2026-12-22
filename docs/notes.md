# Git Concepts and Notes

## 1. Branching

Branching in Git allows developers to work on different features or modifications without affecting the main project.

The `main` branch usually contains the primary version of the project, while feature branches are created for developing new features, fixing bugs, or making changes independently.

For example, I created a feature branch to add documentation to my project. After completing the changes and committing them, I merged the feature branch back into the main branch.

## 2. Remote Repositories

A remote repository is a version of a project hosted on an external platform, such as GitHub.

It allows developers to store their code online, back up their work, and collaborate with other developers.

In my project, I created a GitHub repository and connected it to my local repository using the `origin` remote name.

The `origin` name represents the remote repository, while `-u` sets the upstream branch so that Git can track the remote branch in future operations.

## 3. Pull Requests

A Pull Request (PR) is a feature on GitHub that allows developers to propose changes from one branch to another.

It gives other developers an opportunity to review changes, provide feedback, and discuss modifications before they are merged.

In this exercise, I created a second feature branch, pushed it to GitHub, opened a Pull Request, provided a description of the changes, and completed the merge through GitHub.

Pull Requests are useful for collaboration, code review, and maintaining code quality.

## 4. Merging

Merging is the process of combining changes from one branch into another.

For example, after completing my documentation work in a feature branch, I switched back to the main branch and merged the feature branch into it.

Merging allows completed work to become part of the main project without manually copying files between branches.

## 6. Difference Between Git Merge and Pull Request

Although both are related to combining changes, they are not exactly the same.

- **Git Merge:** A Git operation that combines changes from one branch into another.
- **Pull Request:** A GitHub collaboration feature used to propose, review, and approve changes before merging them.

A Pull Request provides a structured way to review changes before they become part of the main branch.

## 7. Conclusion

This exercise helped me understand how Git and GitHub work together in software development.

I learned how to manage branches, track project changes, connect local repositories to remote repositories, and use Pull Requests to collaborate and merge changes.

These concepts are important when working on individual projects as well as when collaborating with other developers on larger software projects.

