## Installing Ubuntu 20.04 server
### Installing VBox Guest Additions
```
sudo mkdir /media/VBoxGuestAdditions
sudo mount /dev/cdrom /media/VBoxGuestAdditions
cd /media/VBoxGuestAdditions
sudo ./VBoxLinuxAdditions.run
reboot
umount /media/VBoxGuestAdditions
```