\# Session 1 Reflection



\## Q1. Why is a commit history useful when maintaining software?

A commit history records every change, who made it, when, and why (through the commit message). This makes it easy to go back and see how the project changed over time. For example, if a bug appeared after some update, I could run git log to see which commit introduced it and compare it with the version before. In my scm-lab-evidence repository, the history clearly shows the order of my work, from "Add README for SCM evidence repository" to "Add .gitignore" and "Add Session 1 notes". If something broke after one of these, I would know exactly which change to check or undo.



\## Q2. Git vs GitHub

Git is the version control tool that runs on my own computer, while GitHub is an online service that hosts Git repositories and adds features for collaboration. My GitHub Skills repository \[repo name] was created and changed entirely in the browser on GitHub. My scm-lab-evidence repository was created locally with git init, and all commits, branching and merging were done on my computer without needing the internet. Only when I ran git push did it get uploaded to GitHub, which shows Git can work alone, and GitHub is where the repository is shared.



\## Q3. What risk does a branch + pull request reduce?

Working on a branch keeps my changes separate from main, so main stays stable while I work. A pull request lets the changes be reviewed and checked before they are merged. This reduces the risk of putting broken or unfinished code directly into main, which other people depend on. If something is wrong, it can be fixed on the branch without affecting anyone else.



\## Q4. Which commands changed only my computer, and which changed GitHub?

Most commands only changed my computer: git init, git add, git commit, git switch, git merge, git branch -d, git restore and git remote add. These worked on my local repository only. The commands that changed GitHub were git push -u origin main in my own folder and git push in the teammate folder, because they uploaded my commits to GitHub. git clone and git pull downloaded from GitHub, but they only changed my computer, not GitHub.



\## Concept table

| Term | My definition |

|------|---------------|

| Repository | A project folder together with its full history of changes. |

| Working tree | The actual files I can see and edit in my folder. |

| Staging area | The place where I put changes I want to include in the next commit. |

| Commit | A saved snapshot of the project with a message, author and date. |

| Branch | A movable pointer to a line of commits, so work can be done in parallel. |

| Merge | Combining the changes from one branch into another. |

| Remote | A copy of the repository stored on another server, like origin on GitHub. |

| Push / Pull / Clone | Push uploads my commits; pull downloads and merges new commits; clone copies a remote repository to my computer for the first time. |





