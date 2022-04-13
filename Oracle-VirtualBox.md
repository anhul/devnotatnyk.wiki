## Installing Ubuntu 20.04 desktop
### Installing VBox Guest Additions
```
sudo mkdir /media/VBoxGuestAdditions
sudo mount /dev/cdrom /media/VBoxGuestAdditions
cd /media/VBoxGuestAdditions
sudo ./VBoxLinuxAdditions.run
reboot
umount /media/VBoxGuestAdditions
```
## Installing CentOS 7 desktop
### Install prerequisites for VBox Guest Additions
Enable the EPEL repository
```
sudo rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
```
Install all prerequisites
```
sudo yum install perl gcc dkms kernel-devel kernel-headers make bzip2
```
Confirm that kernel-headers installed are matching your currently running kernel. The command should produce a list of kernel header files.
```
ls -l /usr/src/kernels/$(uname -r)
```
If kernel-headers do not match, install those matching your kernel version
```
sudo yum install "kernel-devel-uname-r == $(uname -r)"
```
### Fix problem with `sudo` for the installed user
Add <user> to the `wheel` group
```
su -
usermod -aG wheel user
exit
```