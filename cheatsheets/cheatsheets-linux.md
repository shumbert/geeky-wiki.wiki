# Linux
## Check whether disks are HDDs are SSDs
```
lsblk -d -o name,rota
```
## Find the most recently updated files in a directory
```
find /path/to/directory/ -printf '%T+ %p\n' | sort -r | head
```