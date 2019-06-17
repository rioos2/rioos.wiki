# This page describes what needs to be done when a reboot is needed.


# Reboot system using below command

sudo reboot

### Note

After rebooting a system check iptables entries using below command.


``` sudo iptables -S ```


If FORWARD entry (`FORWARD DROP`) is in drop means VMs doesn't get public connections

So you can set accept for forward connection

``` sudo iptables -P FORWARD ACCEPT ```
