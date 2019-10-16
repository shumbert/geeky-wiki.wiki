# Create a vfat flash drive
First overwrite everything on the flash drive:
```
sudo dd status=progress if=/dev/zero of=/dev/sdb bs=4k && sync
```

Then create a partition:
```
sudo fdisk /dev/sdb
```

Press 'o' to create a new empty DOS partition table, then press 'n' to add a new partition.

Finally format the partition:
```
sudo mkfs.vfat -n 'FLASH' /dev/sdb1
```

# Linux Software RAID
## Set up software RAID + full disk encryption + LVM at installation time on Debian
- Partitioning method: Manual
  - Select both hard drives and create new empty partition tables
  
- On both drives create two partitions:
  - 512MB, primary, use as physical volume for RAID, bootable flag on
  - use remaining space, primary, use as physical volume for RAID
  
- Configure software RAID and create MD devices:
  - RAID1, two primary devices, no spare devices, use /dev/sda1 and /dev/sdb1
  - RAID1, two primary devices, no spare devices, use /dev/sda2 and /dev/sdb2
  
- Configure encrypted volumes:
  - create encrypted volume on /dev/md1
  
- Configure logical volume manager:
  - create volume group (use hostname)
  - select /dev/mapper/md1_crypt as physical volume
  - create logical volumes:
    - root (all available space except the one reserved for swap)
    - swap (all remaining space)
    
- Create /boot partition on /dev/md0:
  - ext2 filesystem
  - mount point /boot
  
- Create / partition on root logical volume:
  - use as ext4
  - mount point /
  
- Create swap partition on swap logical volume:
  - use as swap partition

After installation, install grub on second drive:
```
grub-install /dev/sdb
```
## Software RAID commands:
```
# Check array status
mdadm --detail /dev/md0

# if a drive is failed, replace it, create partitions (use Linux Raid partition type, hex code fd)
# then use the following commands:
mdadm --add /dev/md0 /dev/sda1
mdadm --add /dev/md1 /dev/sda2

# Arrays should rebuild automatically.

# Finally re-install grub on the new disk:
grub-install /dev/sda
```
