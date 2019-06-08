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
## Login and Non Login Shells
The shell program uses a collection of startup scripts to create an environment. Each script has a specific use and affects the login environment differently. Every subsequent script executed can override the values assigned by previous scripts. Startup is configured differently for Login shells and Non login shells.

### Login Shell
A Login shell is started after a successful login. Login shell is the first process that executes under our user ID when we log in to a session. The login process tells the shell to behave as a login shell with a convention: passing argument `0`, which is normally the name of the shell executable, with a `-` character prepended. For example, for Bash shell it will be `-bash`.

When Bash is invoked as a Login shell;
- Login process calls `/etc/profile`
- `/etc/profile` calls the scripts in `/etc/profile.d/`
- Login process calls `~/.bash_profile` or `~/.profile` 
- `~/.bash_profile` or or `~/.profile` calls `~/.bashrc`
- `~/.bashrc` calls `/etc/bashrc`

Examples when login shell is invoked:
- accessing your computer remotely via `ssh`.
- simulating an initial `root` login shell with `sudo -i` or `sudo su -`
- shells created at login of the system

A Login shell can be recognized by the following procedure.
If the output is the name of our shell, prepended by a dash `-`, then it is a login shell.
``` bash
$ sudo -i
# echo $0
-bash
# exit
$ sudo su -
# echo $0
-su

```

### Non Login Shell
A Non login shell is started by a program without a login. In this case, the program just passes the name of the shell executable. For example, for a Bash shell it will be simply bash.

When bash is invoked as a Non login shell:
- Non-login process(shell) calls `~/.bashrc`
- `~/.bashrc` calls `/etc/bashrc`
- `/etc/bashrc` calls the scripts in `/etc/profile.d/`

Examples when non login shell is invoked:
- graphical terminals
- executed scripts
- any other shell instances

A non login shell can be recognized by the following procedure. If the output is the name of our shell only without a dash `-`, than it is non login shell.

```bash
$ echo $0
bash
```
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
2. [Difference between Login shell and Non login shell](http://howtolamp.com/articles/difference-between-login-and-non-login-shell/)