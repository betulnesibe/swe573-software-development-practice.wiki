# Git

## What is Git?

Git is a version management (or control) system that keeps track of versions of files. It is used to track changes and changers, and for collaboration of multiple developers. It is a distributed system meaning that a full repository can be copied to local computers, instead of only existing on a centralized server. As it tracks changes, it helps managing the development history of the project making it easy to review, revert, or integrate changes over time. 

Git is also used to maintain branches (different or parallel versions) of a project and merge them if necessary. This feature allows different features or bug fixes to be developed in isolation and collaboratively and merged with least amount of conflicts during the development of the project.

Although Git and GitHub are used interchangeably from time to time, they are two different things. Git is the tool for version control, while GitHub is a cloud-based hosting service with a web-based interface for Git repositories.


## Git Commands

| Git Command | Description | Example|
|-|-|-|
| **Basics** |
|`git init`| Initializes a new Git repository in the current or specified directory. | `git init` <directory> |
|`git add`| Stages changes in the directory to be committed. | `git add <directory>` (Staging all files) or `git add filename.txt` (Staging a specific file) |
|`git commit`| Commits the staged changes with a message. | `git commit -m "<message>"` |
|`git config`| Sets Git configuration settings. `--global` is used to set options for current user. | `git config --global user.name "<name>"` or `git config --global user.email "<mail address>"` |
|`git status`| Displays changed files and their status (staged, unstaged, and untracked). | `git status` |
|`git clone`| Clones a remote repository to local machine. | `git clone <repo>` |
|`git log`| Displays the commit history of the repository. | `git log` (Lists commits) or `git log --oneline` (Compact view) |
| **Undoing Changes** |
|`git reset`| Unstages changes or resets to a specific commit. | `git reset <file>` (Unstage changes) or `git reset --hard HEAD~1` (Undo last commit) |
|`git clean`| Displays untracked files from the working directory. | `git clean -n` (Display untracked files) |
|`git clean`| Removes untracked files from the working directory. | `git clean -f` (Remove untracked files) or `git clean -fd` (Remove untracked files and directories) |
|`git revert`| Creates a new commit that reverses changes from a previous commit. | `git revert <commit>` |
| **Remote Repositories** |
|`git pull`| Fetches and merges changes from the remote repository. | `git pull origin <remote>` (Pull from the remote) |
|`git push`| Pushes the changes to the remote repository. | `git push origin <remote> <branch>` (Push changes to the remote under the named branch) |
| **Branches** |
|`git branch`| Lists, creates, or deletes branches. | `git branch` (List branches) or `git branch <branch>` (Create a new branch) or `git branch -d <branch>` (Delete a branch)|
|`git checkout`| Switches between branches. | `git checkout <branch>` (Switch to the existing branch) or `git checkout -b <branch>` (Switch to a newly created branch)|
|`git merge`| Merges a branch into the current branch. | `git merge <branch>` (Merge feature branch into the current branch) |

## Resources
* https://www.w3schools.com/git/git_help.asp?remote=github
* https://www.datacamp.com/blog/all-about-git
* https://www.atlassian.com/git/tutorials/what-is-version-control
* https://git-scm.com/doc
* Open AI ChatGPT