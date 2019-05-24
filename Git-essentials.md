## Table Of Contents
- [Git installation and update](#git-installation-and-update)
- [Git configuration](#git-configuration)
- [Git project creation](#git-project-creation)
- [Git basics](#git-basics)
  - [Recording changes to repository](#recording-changes-to-repository)
  - [Viewing the commit history](#viewing-the-commit-history)
  - [Undoing things](#undoing-things)
  - [Working with remotes](#working-with-remotes)
- [References](#references)

## Git installation and update
**Ubuntu**

Check the current version of Git.
```
git --version
```

Add the git repo to have the latest stable Git release.
```
sudo add-apt-repository ppa:git-core/ppa
```
Update the list of software from the available repositories.
```
sudo apt-get update
```
Install the new version of Git.
```
sudo apt-get install git -y
```
Check the new version of Git.
```
git --version
```
## Git configuration

Check general git configurations.
```
git config --list
```
Set username and email, check changes.
This is important because every Git commit uses this information, and it’s immutably baked into the commits you start creating.
```
git config --global user.name "User Name"
git config --global user.email "username@email.com"
git config user.name
```
Set the editor for typing the commit message. 
```
git config --global core.editor <editor>
```
## Git project creation
Create a new folder where the project will be located.
Initialize git in the folder. All subfolders and files will be under source control now. `.git ` folder will be generated.
```
git init
```
The other way is to clone the existing git project.
```
git clone https://github.com/anhul/devnotatnyk.wiki.git
```
## Git basics
### Recording changes to repository
```
git status
```
Shows state of files, the branch you are on.
```
git add <file>
```
Stage changes in the modified file. Used also to begin tracking the file which is not tracked yet.
```
git diff
```
Shows changes between what is in the working tree and the staging area.
```
git diff --staged
```
Shows changes between what is in the staging area and in the last commit.
```
git commit
```
Commits changes in the staging area. The changes in the working tree are not affected.
Opens an editor configured for Git in order to write commit message.  
```
git commit -m "<commit_message>"
```
Commits changes in the staging area, the commit message must be specified.
 
```
git commit -a -m "<commit_message>"
```
Commits changes in the working tree by skipping the staging area. Untracked files are not affected.
```
git rm <file>
```
Removes the file from Git. Removes it from the staging area and also removes the file from the working directory so you don’t see it as an untracked file the next time.
```
git rm --cached <file>
```
Removes the file from the staging area but keeps it in the working tree.
```
git mv <file_from> <file_to>
```
Renames the file and stages it.
### Viewing the commit history
```
git log
```
Lists the commits made in the repository in reverse chronological order — that is, the most recent commits show up first.
```
git log -<n>
```
Lists the <n> last commits.
```
git log -p
```
Lists the commits and shows the difference (the patch output) introduced in each commit.
### Undoing things
```
git commit --amend
```
Replaces the last commit entirely with a new, improved commit that pushes the old commit out of the way and puts the new commit in its place. Effectively, it’s as if the previous commit never happened, and it won’t show up in your repository history.
```
git reset HEAD <file>
```
Unstages the staged file.
```
git checkout -- <file>
```
Removes changes in a file which is in the working tree.
### Working with remotes
```
git remote
```
Lists the shortnames of each remote (remote repository)
```
git remote -v
```
Lists the shortnames and URLs of the remotes.
```
git remote add <shortname> <URL>
```
Adds remote explicitly. If you clone a repository, the command automatically adds that remote repository under the name  `origin`.
```
git fetch [<remote>]
```
Fetches any new work that has been pushed to the remote since you cloned (or last fetched from) it. It’s important to note that the git fetch command only downloads the data to your local repository — it doesn’t automatically merge it with any of your work or modify what you’re currently working on.
```
git pull [<remote>]
```
Fetches data from the remote you originally cloned from and automatically tries to merge it into the code you’re currently working on.
```
git push [<remote> <branch>]
```
Pushes any commits you’ve done back up to the remote server. This command works only if nobody has pushed in the meantime. If you and someone else clone at the same time and they push upstream and then you push upstream, your push will rightly be rejected. 
```
git remote show <remote>
```
Lists the URL for the remote repository as well as the tracking branch information.
```
git remote rename <remote_old> <remote_new>
```
Changes a remote’s shortname.

### Git branches
```
git branch
```
Lists all local branches
### Working with remote branches

## References
1. [Pro Git](https://git-scm.com/book/en/v2)