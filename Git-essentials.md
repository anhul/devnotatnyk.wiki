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
```
git branch <branch_name>.
```
Creates new branch <branch_name>.
```
git checkout <branch_name>
```
Switches to the <branch_name>.
```
git checkout -b <branch_name>
```
Creates new branch and switches to it.
```
git branch -d
```
Deletes branch.
### Merging branches
Before to merge switch to the branch you are going to merge to.
```
e.g.:
git checkout master
``` 
Merge <user_brach> to master. All commits from the <user_branch> will be integrated into master branch. If merge is automatic the is nothing to commit.
```
git merge <user_brach>
```
It is possible to make merge but incorporate all <user_branch> commits into one merge commit.
```
git merge --squash <user_branch>
```
```
git commit
git commit -m "..."
```
### Working with remote branches
```
git remote show <remote>
```
Lists the URL for the remote repository as well as the tracking branch information.

```
eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (toberemote)
$ git checkout master
Switched to branch 'master'
Your branch is up to date with 'origin/master'.

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (master)
$ git branch new_remote_branch

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (master)
$ git branch
  maptoremote
* master
  new_remote_branch
  toberemote

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (master)
$ git status
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (master)
$ git push origin new_remote_branch
Total 0 (delta 0), reused 0 (delta 0)
remote:
remote: Create a pull request for 'new_remote_branch' on GitHub by visiting:
remote:      https://github.com/anhul/GitHubTutorial/pull/new/new_remote_branch
remote:
To https://github.com/anhul/GitHubTutorial.git
 * [new branch]      new_remote_branch -> new_remote_branch

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (master)
$ git remote show origin
* remote origin
  Fetch URL: https://github.com/anhul/GitHubTutorial.git
  Push  URL: https://github.com/anhul/GitHubTutorial.git
  HEAD branch: master
  Remote branches:
    fix1              tracked
    fix2_remote       tracked
    master            tracked
    new_remote_branch tracked
    toberemote        tracked
  Local branches configured for 'git pull':
    maptoremote merges with remote toberemote
    master      merges with remote master
    toberemote  merges with remote toberemote
  Local refs configured for 'git push':
    master            pushes to master            (up to date)
    new_remote_branch pushes to new_remote_branch (up to date)
    toberemote        pushes to toberemote        (up to date)

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (master)
$ git checkout new_remote_branch
Switched to branch 'new_remote_branch'

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (new_remote_branch)
$ git status
On branch new_remote_branch
nothing to commit, working tree clean

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (new_remote_branch)
$ git checkout master
Switched to branch 'master'
Your branch is up to date with 'origin/master'.

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (master)
$ git checkout new_remote_branch
Switched to branch 'new_remote_branch'

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (new_remote_branch)
$ git fetch origin

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (new_remote_branch)
$ git pull origin
You asked to pull from the remote 'origin', but did not specify
a branch. Because this is not the default configured remote
for your current branch, you must specify a branch on the command line.

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (new_remote_branch)
$ git checkout new_remote_branch origin/new_remote_branch
error: pathspec 'origin/new_remote_branch' did not match any file(s) known to git

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (new_remote_branch)
$ git checkout master
Switched to branch 'master'
Your branch is up to date with 'origin/master'.

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (master)
$ git checkout new_remote_branch origin/new_remote_branch
error: pathspec 'origin/new_remote_branch' did not match any file(s) known to git

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (master)
$ git remote show origin
* remote origin
  Fetch URL: https://github.com/anhul/GitHubTutorial.git
  Push  URL: https://github.com/anhul/GitHubTutorial.git
  HEAD branch: master
  Remote branches:
    fix1              tracked
    fix2_remote       tracked
    master            tracked
    new_remote_branch tracked
    toberemote        tracked
  Local branches configured for 'git pull':
    maptoremote merges with remote toberemote
    master      merges with remote master
    toberemote  merges with remote toberemote
  Local refs configured for 'git push':
    master            pushes to master            (up to date)
    new_remote_branch pushes to new_remote_branch (up to date)
    toberemote        pushes to toberemote        (up to date)

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (master)
$ git checkout --track new_remote_branch origin/new_remote_branch
fatal: missing branch name; try -b

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (master)
$ git checkout --track -b new_remote_branch origin/new_remote_branch
fatal: A branch named 'new_remote_branch' already exists.

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (master)
$ git checkout --track origin/new_remote_branch
fatal: A branch named 'new_remote_branch' already exists.

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (master)
$ git checkout new_remote_branch
Switched to branch 'new_remote_branch'

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (new_remote_branch)
$ git branch -u origin/new_remote_branch
Branch 'new_remote_branch' set up to track remote branch 'new_remote_branch' from 'origin'.

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (new_remote_branch)
$ git remote show origin
* remote origin
  Fetch URL: https://github.com/anhul/GitHubTutorial.git
  Push  URL: https://github.com/anhul/GitHubTutorial.git
  HEAD branch: master
  Remote branches:
    fix1              tracked
    fix2_remote       tracked
    master            tracked
    new_remote_branch tracked
    toberemote        tracked
  Local branches configured for 'git pull':
    maptoremote       merges with remote toberemote
    master            merges with remote master
    new_remote_branch merges with remote new_remote_branch
    toberemote        merges with remote toberemote
  Local refs configured for 'git push':
    master            pushes to master            (up to date)
    new_remote_branch pushes to new_remote_branch (up to date)
    toberemote        pushes to toberemote        (up to date)

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (new_remote_branch)
$ git checkout master
Switched to branch 'master'
Your branch is up to date with 'origin/master'.

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (master)
$ git branch one_more

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (master)
$ git push -u origin one_more
Total 0 (delta 0), reused 0 (delta 0)
remote:
remote: Create a pull request for 'one_more' on GitHub by visiting:
remote:      https://github.com/anhul/GitHubTutorial/pull/new/one_more
remote:
To https://github.com/anhul/GitHubTutorial.git
 * [new branch]      one_more -> one_more
Branch 'one_more' set up to track remote branch 'one_more' from 'origin'.

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (master)
$ git remote show origin
* remote origin
  Fetch URL: https://github.com/anhul/GitHubTutorial.git
  Push  URL: https://github.com/anhul/GitHubTutorial.git
  HEAD branch: master
  Remote branches:
    fix1              tracked
    fix2_remote       tracked
    master            tracked
    new_remote_branch tracked
    one_more          tracked
    toberemote        tracked
  Local branches configured for 'git pull':
    maptoremote       merges with remote toberemote
    master            merges with remote master
    new_remote_branch merges with remote new_remote_branch
    one_more          merges with remote one_more
    toberemote        merges with remote toberemote
  Local refs configured for 'git push':
    master            pushes to master            (up to date)
    new_remote_branch pushes to new_remote_branch (up to date)
    one_more          pushes to one_more          (up to date)
    toberemote        pushes to toberemote        (up to date)

eanhuli@UA-00000286 MINGW64 /h/Gitrepo/GitHubTutorial (master)
$

```
**Removing remote branches**
```
git push <remote> --delete <remote branch>
```
Basically all this does is remove the pointer from the server. The Git server will generally keep the data there for a while until a garbage collection runs, so if it was accidentally deleted, it’s often easy to recover.
## References
1. [Pro Git](https://git-scm.com/book/en/v2)