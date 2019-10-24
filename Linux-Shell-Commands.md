## What is Shell
Shell is a macro processor which allows for an interactive or non-interactive command execution.
The terminal window contains **shell**, and shell allows you by use of commands to interact with your computer, hence retrieve or store data, process information and various other simple or even extremely complex tasks. 

## Creating files
Creates new empty file.
```
touch file1.txt
```
Creates new file and writes the specified line of text.
```
echo text_line > file1.txt
 or
echo "text_line" > file1.txt
```
Appends the line of text to the file.
```
echo "next_line" >> file1.txt
```
## Printing folder content
Lists only hidden files in a folder
```
ls -ld .?*
```
## Check OS version in Linux

```
$ cat /etc/os-release
NAME="SLES"
VERSION="12-SP2"
VERSION_ID="12.2"
PRETTY_NAME="SUSE Linux Enterprise Server 12 SP2"
ID="sles"
ANSI_COLOR="0;32"
CPE_NAME="cpe:/o:suse:sles:12:sp2"
```
```
$ lsb_release -a
LSB Version:    n/a
Distributor ID: SUSE
Description:    SUSE Linux Enterprise Server 12 SP2
Release:        12.2
Codename:       n/a
```
```
$ hostnamectl
   Static hostname: SC-2-2
         Icon name: computer-desktop
           Chassis: desktop
        Machine ID: 84888cf4cd7726865105ae365be3cce0
           Boot ID: 04f9facc592045eba90ac69090fb47b9
  Operating System: SUSE Linux Enterprise Server 12 SP2
       CPE OS Name: cpe:/o:suse:sles:12:sp2
            Kernel: Linux 4.4.121-92.85.1.15720.0.PTF.1089066-default
      Architecture: x86-64

```
Print Linux kernel version
```
$ uname -r
4.4.121-92.85.1.15720.0.PTF.1089066-default
```
## Handling processes.
Show PID of the current shell.
```
$ echo $$
28508
```
Show the processes for the current shell. 
```
$ ps
  PID TTY          TIME CMD
  975 pts/4    00:00:00 bash
 7534 pts/4    00:00:00 ps
```
**PID** – the unique process ID

**TTY**– terminal type that the user is logged into.

**TIME**– amount of CPU in minutes and seconds that the process has been running.

**CMD**– name of the command that launched the process.

Show the processes for the user.
```
$ ps -u <user>
  PID TTY          TIME CMD
12095 ?        00:00:00 sshd
12165 pts/2    00:00:00 bash
16811 pts/4    00:00:00 top
19556 pts/2    00:00:00 ps
```
Root user
```
ps -u root
```
Show details for the process identified by a certain PID.
```
$ ps 16811
  PID TTY      STAT   TIME COMMAND
16811 pts/4    S+     0:00 top
```
```
$ ps -p 16811
  PID TTY          TIME CMD
16811 pts/4    00:00:00 top
```
```
$ ps --pid=16811
  PID TTY          TIME CMD
16811 pts/4    00:00:00 top
```
