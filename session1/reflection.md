# Session 1 Reflection

## Q1. Why is a commit history useful?

Commit history is useful for maintenance because it allows me to track changes, identify mistakes and restore previous versions of files. If my log files were not being tracked, I would first check commit `951961b`. In that commit, I added a `.gitignore` file containing `*.log`. This prevented Git from tracking untracked log files without deleting them from my computer.

## Q2. Git and GitHub

Git is a version control system, while GitHub is an online platform for hosting Git repositories. Before pushing to GitHub, I could create, edit, stage and commit files in `scm-lab-evidence`. During the browser exercise in `skills-introduction-to-github`, I created a branch named `my-first-branch`, committed the `PROFILE.md` file, opened pull request #2 and merged the changes into `main`.

## Q3. Pull requests

A pull request reduces the risk of merging incorrect or unreviewed changes into the `main` branch. If I had committed `PROFILE.md` directly to `main`, I would have bypassed the review process, potentially introducing errors or unwanted changes. Before merging, `PROFILE.md` was in the `my-first-branch` branch. It was not part of the `main` branch until the pull request was merged.

## Q4. Commands

The `git add`, `git commit` and `git merge` commands changed my local repository. The `git pull` command retrieved and integrated changes from GitHub into my local repository. Meanwhile, the `git push` command uploaded my local commits to GitHub and updated the remote repository.

## Concept table

| Term | My definition |
|---|---|
| Repository | The `scm-lab-evidence` project and its commit history. |
| Working tree | The files I created and modified in my local project folder. |
| Staging area | The area where `README.md` was prepared for committing after using `git add`. |
| Commit | Commit `c8c15c4`, which saved a snapshot of the project with a message. |
| Branch | The `session1-notes` branch, which allowed me to work separately from `main`. |
| Merge | Combining the changes from `session1-notes` into `main`. |
| Remote | The `origin` reference connected to my GitHub repository. |
| Push / Pull / Clone | Push uploads commits, pull retrieves and integrates changes, and clone creates a local copy of a repository. |
