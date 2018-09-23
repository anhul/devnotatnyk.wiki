## Contents
- [Git installation and update](#git-installation-and-update)
- [Git configuration](#git-configuration)
- Git basic command set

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
```
git config --global user.name "User Name"
git config --global user.email "username@email.com"
git config user.name
```
