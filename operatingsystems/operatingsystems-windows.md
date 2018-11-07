# Windows XP
## List component services in each process
```
tasklist /svc
```

# Shrink Windows VM virtual hard drive
## Disk clean up (guest)
Open the disk clean up utility, select clean system files and make sure Windows updates are selected. On older Windows version you may have to install an [update](https://support.microsoft.com/en-us/help/2852386/disk-cleanup-wizard-addon-lets-users-delete-outdated-windows-updates-o) to get the Windows updates clean up option.

## Zero out free disk space (guest)
Use [SDelete](https://docs.microsoft.com/en-us/sysinternals/downloads/sdelete) to zero out free space:
```
cmd> sdelete64.exe -z C:
```

## Compact the virtual hard drive (host)
Shut down the guest then use the following command to compact the virtual drive:
```
VBoxManage modifymedium disk <filename> --compact
```