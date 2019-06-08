## General

**Environmental variables** are variables that are defined for the current shell and are inherited by any child shells or processes. Environmental variables are used to pass information into processes that are spawned from the shell.

**Shell variables** are variables that are contained exclusively within the shell in which they were set or defined. They are often used to keep track of ephemeral data, like the current working directory.
```
~$ MYVAR=8
~$ echo $MYVAR
8
~$ bash           //starts new bash shell
~$ echo $MYVAR
                  //MYVAR is not visible within the new bash
~$ exit           //back to the previous bash
exit
~$ echo $MYVAR
8
```
By convention, these types of variables are usually defined using all capital letters. This helps users distinguish environmental variables within other contexts.

## Printing Shell and Environmental Variables
Each shell session keeps track of its own shell and environmental variables. We can access these in a few different ways.

**Environmental variables**

We can see a list of all of our environmental variables by using the `env` or `printenv` commands.
```bash
printenv
```
or
```
env
```
Specific environmental variable can be printed in the following way:
```
printenv <VAR>
```
e.g:
```
~$ printenv HOME
/home/andriy
```
Using `echo` command:
```
echo $HOME
```
**Shell variables**

The set command can be used to show shell variables. If we type set without any additional parameters, we will get a list of all shell variables, environmental variables, local variables, and shell functions:
```
set
```
To filter out shell functions the next command can be used:
```
(set -o posix; set)
```
## Setting Shell and Environmental Variables

To make an environment variable create the shell variable and apply `export` command:
```
<VAR>=<value>
export <VAR>
```
One line command:
```
export <VAR>=<value>
```
e.g:
```
~$ export VAR1=/home/andriy/Documents
~$ cd $VAR1
~/Documents$
```
The next example describes how to create environment variable and pass it to the child process and what happens when we back to the parent process.
```
~$ MYVAR=8                //shell variable created
~$ printenv | grep MYVAR  //shell variable not printed
~$ set | grep MYVAR
MYVAR=8
~$ export MYVAR           //create environmental variable from shell variable
~$ printenv | grep MYVAR  //variable is printed now
MYVAR=8
~$ set | grep MYVAR
MYVAR=8
~$ bash                   //start child bash session
~$ printenv | grep MYVAR  //variable is visible in child bash session
MYVAR=8
~$ NEWVAR=9               //create new shell variable in child process
~$ export NEWVAR          //make the environment variable
~$ printenv | grep NEWVAR
NEWVAR=9
~$ exit                   //back to the parent bash session
exit
~$ printenv | grep MYVAR
MYVAR=8
~$ printenv | grep NEWVAR //variable is not visible from within the parent process
```
**Note!** Environmental variables are only passed to child processes. There isn't a built-in way of transferring environmental variables to the parent shell from the child one. When we exit child process its environment is destroyed.

## Removing variables
To change environmental variable to back into a shell variable:
```
export -n <VAR>
```
To completely remove a variable, either shell or environmental.
```
unset <VAR>
```
## Common Environmental and Shell Variables

**SHELL:** This describes the shell that will be interpreting any commands you type in.

**USER:** The current logged in user.

**PWD:** The current working directory.

**OLDPWD:** The previous working directory. This is kept by the shell in order to switch back to your previous directory by running `cd -`.

**PATH:** A list of directories that the system will check when looking for commands. When a user types in a command, the system will check directories in this order for the executable.

**HOME:** The current user's home directory.

## Prepending and appending PATH variable

Appending `PATH` variable 
```
PATH=$PATH:<new_path>:<another_path>
```
Prepending `PATH` variable 
```
PATH=<new_path>:<another_path>$PATH:
```
e.g:
```
~$ printenv PATH
/home/andriy/bin:/home/andriy/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
$ PATH=$PATH:~/app1
~$ printenv PATH
/home/andriy/bin:/home/andriy/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:/home/andriy/app1
~$ PATH=~/app2:$PATH
~$ printenv PATH
/home/andriy/app2:/home/andriy/bin:/home/andriy/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:/home/andriy/app1
```
## Setting Environmental Variables at Login

The bash shell reads different configuration files depending on how the session is started.

One distinction between different sessions is whether the shell is being spawned as a **"login"** or **"non-login"** session.

A session started as a **login** session will reads the first file that it can find out of `~/.bash_profile`, `~/.bash_login`, and `~/.profile` and does not read any further files.

In contrast, a session defined as a **non-login** shell will read /etc/bash.bashrc and then the user-specific `~/.bashrc` file to build its environment.

Fortunately, most Linux distributions configure the login configuration files to source the non-login configuration files. This means that you can define environmental variables that you want in both inside the non-login configuration files. They will then be read in both scenarios.

We will usually be setting user-specific environmental variables, and we usually will want our settings to be available in both login and non-login shells. This means that the place to define these variables is in the **~/.bashrc** file.

1. [How To Read and Set Environmental and Shell Variables](https://www.digitalocean.com/community/tutorials/how-to-read-and-set-environmental-and-shell-variables-on-a-linux-vps)