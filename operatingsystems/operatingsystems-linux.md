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

# BPF
## Links
- [Kernel analysis with bpftrace](https://lwn.net/Articles/793749/)
