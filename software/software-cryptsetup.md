# Create encrypted flash drive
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
# Manually mount encrypted LVM logical volume
## Identify the encrypted device
```
$ sudo lsblk -f /dev/sdb
NAME   FSTYPE      LABEL UUID                                 MOUNTPOINT
sdb                                                           
├─sdb1 ext2              763b1a31-0a41-453c-aebb-8f28e45b19db 
├─sdb2                                                        
└─sdb5 crypto_LUKS       92e4fc6c-eac0-434e-9d4c-316449a0f122 
$ sudo file -s /dev/sdb5
/dev/sdb5: LUKS encrypted file, ver 1 [aes, xts-plain64, sha1] UUID: 92e4fc6c-eac0-434e-9d4c-316449a0f122
```

## Open LUKS device
```
$ sudo cryptsetup luksOpen /dev/sdb5 encrypted_device
Enter passphrase for /dev/sdb5: ****************
```

## Identify volume group
```
$ sudo vgdisplay --short
  "alice-vg" <465.52 GiB [<465.52 GiB used / 0    free]
  "bob-vg" <1.82 TiB [<1.82 TiB used / 0    free]
```

## List logical volumes
```
$ sudo lvs -o lv_name,lv_size -S vg_name=bob-vg
  LV     LSize  
  root     1.80t
  swap_1 <15.73g
```

## Activate logical volumes
```
$ sudo lvchange -ay bob-vg/root
```

## Mount the filesystem
```
$ sudo mount /dev/bob-vg/root /mnt
```

## Unmount and deactivate
```
$ sudo umount /dev/bob-vg/root
$ sudo lvs -S "lv_active=active && vg_name=bob-vg"
$ sudo lvchange -an bob-vg/root
$ sudo cryptsetup luksClose encrypted_device
```

# Change the encryption passphrase
There are actually 8 passphrase slots with LUKS encryption. To check which slots are being used:
```
cryptsetup luksDump /dev/<encrypted device>
```
**Note:** in case you have a typical FDE setup (LVM+LUKS) the encrypted device will be the physical partition. Typically /dev/sda1 is boot, /dev/sda2 is a primary partition which contains secondary partition /dev/sda5, and /dev/sda5 is the actual encrypted device.

Add a new passphrase:
```
cryptsetup  luksAddKey /dev/<encrypted device>
```

Remove a passphrase:
```
cryptsetup  luksRemoveKey /dev/<encrypted device>
```
