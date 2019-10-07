# Links
- [An overview of Secure Boot in Debian](https://debamax.com/blog/2019/04/19/an-overview-of-secure-boot-in-debian/)

# Missing firmware
Unofficial non-free images which include firmware packages:
- https://cdimage.debian.org/cdimage/unofficial/non-free/cd-including-firmware/

# Kernel CPU microcode update on Debian-based systems
On debian-based systems, the kernel can update the CPU microcode. The microcode update is kept in volatile memory, thus the kernel updates the microcode during every boot.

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

# Nftables
There is a [wiki](https://wiki.nftables.org/wiki-nftables/index.php/Main_Page).

