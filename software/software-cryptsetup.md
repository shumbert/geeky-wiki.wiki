# Cryptsetup
## Create encrypted flash drive
```
# sudo fdisk /dev/sdb
Command (m for help): n
Partition type
   p   primary (0 primary, 0 extended, 4 free)
   e   extended (container for logical partitions)
Select (default p): p
Partition number (1-4, default 1): 1
First sector (2048-60555263, default 2048): 
Last sector, +sectors or +size{K,M,G,T,P} (2048-60555263, default 60555263): 

Created a new partition 1 of type 'Linux' and of size 28.9 GiB.

Command (m for help): p
Disk /dev/sdb: 28.9 GiB, 31004295168 bytes, 60555264 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x35265a64

Device     Boot Start      End  Sectors  Size Id Type
/dev/sdb1        2048 60555263 60553216 28.9G 83 Linux

Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.

# sudo cryptsetup luksFormat /dev/sdb1
# sudo cryptsetup luksOpen /dev/sdb1 LUKS0001
# sudo mkfs.ext4 /dev/mapper/LUKS0001 -L ENCRYPTED
# sudo cryptsetup luksClose LUKS0001
```
