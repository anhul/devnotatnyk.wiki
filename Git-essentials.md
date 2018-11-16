## Contents
- [Git installation and update](#git-installation-and-update)
- [Git configuration](#git-configuration)
- [Git project creation](#git-project-creation)
- [Git basics](#git-basics)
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

## References
1. [Pro Git](https://git-scm.com/book/en/v2)