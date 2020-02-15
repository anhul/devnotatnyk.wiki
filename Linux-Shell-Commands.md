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
## Disk space and folder/file size
Show disk space
```
$ df -h 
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
### Viewing processes info.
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

**TTY** – terminal type that the user is logged into.

**TIME** – amount of CPU in minutes and seconds that the process has been running.

**CMD** – name of the command that launched the process.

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
Show process exit code.
```
$ echo $?
1
```
Show all processes on the system (`-e`) with additional information (`-f`)
```
$ ps -ef
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  0 січ17 ?     00:00:04 /sbin/init splash
root         2     0  0 січ17 ?     00:00:00 [kthreadd]
root         4     2  0 січ17 ?     00:00:00 [kworker/0:0H]
...
```
**PPID** – parent process ID.

**STIME** – process start time.

Filter process using grep and keyword 'top', but exclude the grep itself (`-v`) from the filtered result
```
$ ps -ef | grep top | grep -v grep
<user>    2146  1650  0 00:00 tty2  00:00:09 nautilus-desktop
<user>    4568  4323  0 00:13 pts/0    00:00:00 top
```
Get pid of the process
```
ps aux|grep 'python3 print-pid.py'|grep -v grep |awk '{print $2}'
```

### Terminating processes
kill command in Linux (located in /bin/kill), is a built-in command which is used to terminate processes manually. kill command sends a signal to a process which terminates the process. If the user doesn’t specify any signal which is to be sent along with kill command then default TERM signal is sent that terminates the process.
```
$ kill -l
 1) SIGHUP       2) SIGINT       3) SIGQUIT      4) SIGILL       5) SIGTRAP
 6) SIGABRT      7) SIGBUS       8) SIGFPE       9) SIGKILL     10) SIGUSR1
11) SIGSEGV     12) SIGUSR2     13) SIGPIPE     14) SIGALRM     15) SIGTERM
16) SIGSTKFLT   17) SIGCHLD     18) SIGCONT     19) SIGSTOP     20) SIGTSTP
21) SIGTTIN     22) SIGTTOU     23) SIGURG      24) SIGXCPU     25) SIGXFSZ
26) SIGVTALRM   27) SIGPROF     28) SIGWINCH    29) SIGIO       30) SIGPWR
31) SIGSYS      34) SIGRTMIN    35) SIGRTMIN+1  36) SIGRTMIN+2  37) SIGRTMIN+3
38) SIGRTMIN+4  39) SIGRTMIN+5  40) SIGRTMIN+6  41) SIGRTMIN+7  42) SIGRTMIN+8
43) SIGRTMIN+9  44) SIGRTMIN+10 45) SIGRTMIN+11 46) SIGRTMIN+12 47) SIGRTMIN+13
48) SIGRTMIN+14 49) SIGRTMIN+15 50) SIGRTMAX-14 51) SIGRTMAX-13 52) SIGRTMAX-12
53) SIGRTMAX-11 54) SIGRTMAX-10 55) SIGRTMAX-9  56) SIGRTMAX-8  57) SIGRTMAX-7
58) SIGRTMAX-6  59) SIGRTMAX-5  60) SIGRTMAX-4  61) SIGRTMAX-3  62) SIGRTMAX-2
63) SIGRTMAX-1  64) SIGRTMAX

```
Send SIGTERM signal to the process.
```
$ kill -SIGTERM 25449
```
Send SIGTERM signal to the process using signal number.
```
$ kill -15 25449
```
## Working with users and groups
Getting current user.
```
$ whoami
username
```
```
$ echo $USER
```
```
$ who
```
```
$ w
```

## References
1. [ps command in Linux with Examples](https://www.geeksforgeeks.org/ps-command-in-linux-with-examples/)
2. [Linux Programmer's Manual SIGNAL(7)](http://man7.org/linux/man-pages/man7/signal.7.html)