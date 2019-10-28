# Links
- [An overview of Secure Boot in Debian](https://debamax.com/blog/2019/04/19/an-overview-of-secure-boot-in-debian/)
- [Debian releases](https://www.debian.org/releases/)

# Debian installer
## Boot parameters
In the first installer screen, press TAB (BIOS boot) or 'e' then down arrow times then end (UEFI boot). Press Enter (BIOS) or F10 (UEFI) to boot the installer with your options.

## Consoles
In text-mode installation use Left Alt + Fn to switch between consoles:
- F1: installer
- F2: shell
- F3: shell
- F4: installer logs

## Partitioning
If you have booted in EFI mode then within the guided partitioning setup there will be an additional partition, formatted as a FAT32 bootable filesystem, for the EFI boot loader. This partition is known as an EFI System Partition (ESP). There is also an additional menu item in the formatting menu to manually set up a partition as an ESP.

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

