# Tarsnap
## Create a new key
```
tarsnap-keygen --keyfile <keyfile> --user <username> --machine <machine>
```

## Create an archive
```
tarsnap -cvf <archivename> /etc/
```

## Create an archive using a different working directory
```
tarsnap -cvf <archivename> -C / etc/
```

## Extract an archive
```
cd /tmp
tarsnap -xvf <archivename>
tarsnap -xvf <archivename> <filename>
```

## List archive contents
```
tarsnap -tvf <archivename>
```

## Delete archive
```
tarsnap -dvf <archivename>
```

## Delete all archives
```
tarsnap --nuke
```

## Dry-runs
```
tarsnap –cvf complete-2014-12-28 --dry-run /
```

## List archives
```
tarsnap --list-archives -v | sort -ik2,3 | column -t
```

## Print statistics
```
tarsnap --print-stats
tarsnap --print-stats -f <archivename>
```

## Rebuild the directory
```
tarsnap --fsck
```
