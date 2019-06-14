# To check public gateway is disabled 

`route -n`

```
rioos@megamswasa:~$ route -n
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
0.0.0.0         10.10.1.2       0.0.0.0         UG    0      0        0 riopriv
10.10.1.0       0.0.0.0         255.255.255.0   U     0      0        0 riopriv
103.212.204.0   0.0.0.0         255.255.255.0   U     0      0        0 riopub
172.17.0.0      0.0.0.0         255.255.0.0     U     0      0        0 docker0
192.168.122.0   0.0.0.0         255.255.255.0   U     0      0        0 virbr0
```

To run below commands to enable public gateway in megamswasa..

`sudo ip route del default`

`sudo ip route add default dev riopub via 103.212.204.1 onlink`

Should like this.
```
root@megamswasa:~# route -n
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
0.0.0.0         103.212.204.1   0.0.0.0         UG    0      0        0 riopub
10.10.1.0       0.0.0.0         255.255.255.0   U     0      0        0 riopriv
103.212.204.0   0.0.0.0         255.255.255.0   U     0      0        0 riopub
172.17.0.0      0.0.0.0         255.255.0.0     U     0      0        0 docker0
192.168.122.0   0.0.0.0         255.255.255.0   U     0      0        0 virbr0
```