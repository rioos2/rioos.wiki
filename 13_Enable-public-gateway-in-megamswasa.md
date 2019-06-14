# To check public gateway is disabled 

`route -n`


To run below commands to enable public gateway in megamswasa..

`sudo ip route del default`

`sudo ip route add default dev riopub via 103.212.204.1 onlink`