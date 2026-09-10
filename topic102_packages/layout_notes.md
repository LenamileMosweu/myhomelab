# Week 1: Storage Layout Audit
## Node 1 lsblk
NAME MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda    8:0    0 388.6M  1 disk 
sdb    8:16   0   186M  1 disk 
sdc    8:32   0     1G  0 disk [SWAP]
sdd    8:48   0     1T  0 disk /var/lib/docker
                               /mnt/wslg/distro
                               /
sde    8:64   0     1T  0 disk 
sdf    8:80   0     1T  0 disk 
## Node 2 (Ubuntu 24.04) lsblk
```text
NAME MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda    8:0    0 388.6M  1 disk 
sdb    8:16   0   186M  1 disk 
sdc    8:32   0     1G  0 disk [SWAP]
sdd    8:48   0     1T  0 disk 
sde    8:64   0     1T  0 disk 
sdf    8:80   0     1T  0 disk /mnt/wslg/distro
                               /
```
## Node 3 (Fedora) lsblk
```text
NAME MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda    8:0    0 388.6M  1 disk 
sdb    8:16   0   186M  1 disk 
sdc    8:32   0     1G  0 disk [SWAP]
sdd    8:48   0     1T  0 disk 
sde    8:64   0     1T  0 disk /mnt/wslg/distro
                               /
sdf    8:80   0     1T  0 disk 
```
