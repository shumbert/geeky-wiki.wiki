# Kernel CPU microcode on Debian-based systems
On debian-based systems, the kernel can update the CPU microcode. The microcode update is kept in volatile memory, thus the BIOS/UEFI or kernel updates the microcode during every boot.

Enable contrib and non-free in /etc/apt/sources.list:
```
deb http://security.debian.org/ stretch/updates main contrib non-free
deb-src http://security.debian.org/ stretch/updates main contrib non-free
deb  http://deb.debian.org/debian stretch main contrib non-free
deb-src  http://deb.debian.org/debian stretch main contrib non-free
```

Then:
```
apt update
apt install amd64-microcode intel-microcode
```

## Check the microcode version
```
dmesg | grep "microcode updated early to"
journalctl -b -k | grep "microcode updated early to"
zgrep "microcode updated early to" /var/log/kern.log*
```

## Disable kernel CPU microcode update
In GRUB2 add the following kernel command line parameter: dis_ucode_ldr.
