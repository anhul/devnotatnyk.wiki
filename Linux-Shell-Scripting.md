## What is Shell
Shell is a macro processor which allows for an interactive or non-interactive command execution.
The terminal window contains **shell**, and shell allows you by use of commands to interact with your computer, hence retrieve or store data, process information and various other simple or even extremely complex tasks. 

## The Most Popular Shell Environments
- sh (Bourne shell)
- bash (Bourne Again shell) 
- ksh (Korn shell)
- csh (C-shell)
- tcsh (TENEX C Shell)

To list available shells.
```
cat /etc/shells
```
To print default shell.
```
echo $SHELL
```
## Login and non-login shells
## Writing Shell Scripts
Shell script file name format: **`my_script.sh`** 

An example script.
The first line is called a **`hashbang`** or **`shebang`**. It tells Unix that this script should be run through the **`/bin/bash`** shell.
```
#!/bin/bash
pwd
echo "Script example"
```
Give to the script execute permission to make it runnable.
```
chmode +x my_script.sh
```
Execute script
```
./my_script.sh
```
Execute script explicitly using bash shell interpreter.
```
bash my_script.sh
```
## References
1. [Bash Scripting Tutorial for Beginners](https://linuxconfig.org/bash-scripting-tutorial-for-beginners)