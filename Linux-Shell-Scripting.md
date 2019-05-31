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
## Writing Shell Scripts
Shell script file name format: **`my_script.sh`** 

An example script.
```
#!/bin/bash
pwd
echo "Script example"
```
Before to run scriptkdk 
```