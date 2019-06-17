For SAP there is a need to partition SUSE Linux in a specific way. 

Upon launch, configure the VM as follows.

# Step 1 - Launch suse VM with root size(50 GB)

https://drive.google.com/file/d/1WHbXpbcASRotQ3Ap0eSsY1RYFoZkunQ5/view?usp=sharing


# Step 2 Attach New disk to VM

refer attach_disk_video


# Step 3 Create directories and set size

https://drive.google.com/file/d/1Em-xD2C0mZccufsI6Uuhm-JwEvfDTQ6a/view?usp=sharing


# Step 4 Add entries in fstab

https://drive.google.com/file/d/1j1RhFmErB52a8XOk58p8l8ouIOlWbGI-/view?usp=sharing


```
Set swap size to new partitions 
mkswap /dev/vda5
swapon /dev/vda5
```

Refer disk partitions in suse using fdisk

https://www.suse.com/support/kb/doc/?id=7018329

Refer swap size

http://www.linuxandubuntu.com/home/how-to-create-or-increase-swap-space-in-linux/