# Session 1 Reflection

## Q1. Why is a commit history useful when maintaining software?
Commit history is useful because it allows developers to see what changes were made to a project and when they were made. For example, if a bug appears after updating the software, I can check my previous commits to find which change might have caused the problem. My own history shows `c22eb24` (Add README), `ead53db` (Add student name to README), `b6fd2ba` (Add .gitignore) and `5c36f17` (Add Session 1 notes), so I can see exactly when each file changed and go back to any of these versions if needed. The commit messages also help me understand what I changed earlier, which makes it easier to track errors and fix problems.

## Q2. Explain the difference between Git and GitHub, using your two repositories as examples.
Git is a version control tool that runs on my computer and tracks changes in my project files. GitHub is an online platform that stores Git repositories and adds collaboration features such as pull requests. In my `skills-introduction-to-github` repository, I did everything on the GitHub website: I created the branch `my-first-branch`, committed a file and merged pull request #2 in the browser. My `scm-lab-evidence` repository was created with Git on my own computer using commands such as `git init`, `git commit` and `git merge`, and I then used `git push` to upload it to GitHub.

## Q3. What risk does using a branch and pull request reduce?
Using a branch and pull request reduces the risk of making mistakes directly in the main branch. I can work on a separate branch without affecting the main version of the project. The pull request also allows the changes to be reviewed and checked before they are merged into main. In my exercise, the automatic checks passed before I merged pull request #2. This helps prevent bugs and unwanted changes from affecting the project.

## Q4. Which commands changed only your computer and which changed GitHub?
Commands such as `git init`, `git add`, `git commit`, `git switch`, `git merge`, `git restore` and `git branch -d` only changed my local repository on my computer. Commands such as `git status`, `git diff` and `git log` only showed information and did not change anything. The `git push` command uploaded my local commits to GitHub, both from my own folder and from the teammate folder. Meanwhile, `git clone` and `git pull` downloaded commits from GitHub to my computer without changing GitHub.

## Concept table

|Term|Meaning in one sentence|
|-|-|
|Repository|A place where all your project files and their history are stored.|
|Working tree (working directory)|The files you can see and edit on disk right now, as they stand in the branch you have checked out.|
|Staging area (index)|A place where you select and prepare changes before saving them in a commit.|
|Commit|A saved snapshot of the staged changes, with a message, an author and a date, that becomes part of the project history.|
|Branch|A movable pointer to a line of commits, so you can work on something separately without affecting other work.|
|Merge|Combining the commits from one branch into another, for example git merge feature while you are on main.|
|Remote|A copy of the repository on another server, such as GitHub, usually called origin.|
|Push / Pull / Clone|Push sends your local commits to the remote, pull downloads new commits from it and merges them in, and clone copies a whole remote repository to your computer for the first time.|



