# This page will have information on how to attach disks to a running VM

Refer video to manually attach disk to VMs

https://drive.google.com/file/d/14GGU1hn-jYpNKS2noN9tRXm40C6Etj_2/view?usp=sharing

Disk section

```
   <disk type='network' device='disk'>
      <driver name='qemu' type='raw'/>
      <auth username='libvirt'>
        <secret type='ceph' uuid='14fa5286-bfff-11e8-b789-af083e12eb72'/>
      </auth>
      <source protocol='rbd' name='rio/nodelet-tamil-disk2.servernet.in'>
        <host name='103.212.204.176' port='6789'/>
      </source>
      <backingStore/>
      <target dev='vdc' bus='virtio'/>
      <alias name='virtio-disk2'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x07' function='0x0'/>
    </disk>
```

Using `detach disks` re-do same as backway..