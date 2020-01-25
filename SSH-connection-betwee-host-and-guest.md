## Configuring SSH
Let’s configure SSH access to guest system from our host machine with the following steps:
1) Start the guest VM and install `openssh-server` on guest machine. 
If you are on a Debian/Ubuntu VM, you can follow with the terminal commands:
```
$ sudo apt-get install openssh-server
```
2) Now make sure your SSH service is running in your background:
```
$ sudo service ssh status
```
```
ssh.service - OpenBSD Secure Shell server
   Loaded: loaded (/lib/systemd/system/ssh.service; enabled; vendor preset: enab
   Active: active (running) since Sat 2020-01-25 23:23:19 EET; 33s ago
 Main PID: 1976 (sshd)
    Tasks: 1 (limit: 2306)
   CGroup: /system.slice/ssh.service
           └─1976 /usr/sbin/sshd -D
```
`active (running)` label in green color indicated that the SSH works fine on the system.
Alternatively, grep process `sshd`.
```
$ ps -ef|grep sshd|grep -v grep
root      1976     1  0 23:23 ?        00:00:00 /usr/sbin/sshd -D
``` 

3) Check the local IP address of the guest VM:
```
$ hostname -I
10.0.2.15
```

## References
1. [Port Forwarding for SSH & HTTP on VirtualBox](https://medium.com/platform-engineer/port-forwarding-for-ssh-http-on-virtualbox-459277a888be)
2. [How to Enable OpenSSH Server in Windows 10](https://winaero.com/blog/enable-openssh-server-windows-10/)