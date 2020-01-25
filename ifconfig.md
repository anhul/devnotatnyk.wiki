## ifconfig
`ifconfig` stands for "interface configuration." It is used to view and change the configuration of the network interfaces on your system.

Show all enabled (UP) network interfaces
```
$ ifconfig
```
```
enp1s0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether c8:5b:77:6e:j0:74  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 346  bytes 131531 (131.5 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 346  bytes 131531 (131.5 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

wlp2s0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.0.0.104  netmask 255.255.255.0  broadcast 10.0.0.255
        inet6 fe80::1b2e:d8d5:8da6:bea1  prefixlen 64  scopeid 0x20<link>
        ether 84:ef:19:d7:8a:78  txqueuelen 1000  (Ethernet)
        RX packets 128268  bytes 156881321 (156.8 MB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 61405  bytes 9941804 (9.9 MB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```
**enp1s0:** first cabled ethernet interface, it is enabled `UP`, supports `BROADCAST` and `MULTICAST`, physical MAC address of the network controller card is `c8:5b:77:6e:j0:74`.

**wlp2s0:** first wireless ethernet interface, it is enabled `UP` and is `RUNNING`, supports `BROADCAST` and `MULTICAST`, physical MAC address of the wireless network adapter is `84:ef:19:d7:8a:78`, IPv4 address assigned for this IP device in local private network is `10.0.0.104`, IPv6 address is `fe80::1b2e:d8d5:8da6`.

**lo:** `LOOPBACK` interface, this is a special network interface that the system uses to communicate with itself. IP address `127.0.0.1` is assigned to it, which is known as a `localhost` IP. Can be used to access in web browser the Web server or Jenkins application which are installed on the local machine. 

Disable network interface
```
sudo ifconfig <interface> down
```
```
$ sudo ifconfig enp1s0 down
[sudo] password:
$ ifconfig enp1s0
enp1s0: flags=4098<BROADCAST,MULTICAST>  mtu 1500
        ether c8:5b:76:6e:d0:e4  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```
Enable network interface
```
sudo ifconfig <interface> up
```
```
$ sudo ifconfig enp1s0 up
andriy@andriy-Lenovo-ideapad-510-15IKB:~$ ifconfig enp1s0
enp1s0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether c8:5b:76:6e:d0:e4  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```
Show all interfaces, enabled and disabled
```
ifconfig -a
```
## hostname
Show ip address of the host
```
hostname -I
10.0.2.15
```
## References
1. [Linux ifconfig command](https://www.computerhope.com/unix/uifconfi.htm)