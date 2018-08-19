# Create a bootable macOS ISO
Download macOS High Sierra:
- open App Store, search for High Sierra and click Download
- the installer will launch, just close it with Command+Q

In a terminal enter the following commands:
```
hdiutil create -o /tmp/HighSierra.cdr -size 7316m -layout SPUD -fs HFS+J
hdiutil attach /tmp/HighSierra.cdr.dmg -noverify -nobrowse -mountpoint /Volumes/install_build
asr restore -source /Applications/Install\ macOS\ High\ Sierra.app/Contents/SharedSupport/BaseSystem.dmg -target /Volumes/install_build -noprompt -noverify -erase
hdiutil detach /Volumes/OS\ X\ Base\ System
hdiutil convert /tmp/HighSierra.cdr.dmg -format UDTO -o /tmp/HighSierra.iso
mv /tmp/HighSierra.iso.cdr ~/Desktop/HighSierra.iso
```

# Run macOS High Sierra in VirtualBox
** Note: ** instructions from https://www.howtogeek.com/289594/how-to-install-macos-sierra-in-virtualbox-on-windows-10/

## Create the VM
Create the VM using the following settings:
- OS: Mac OS X
- Version: Mac OS X (64-bit)
- memory: >4096MB

Then open the VM settings:
- System > Motherboard: remove floppy from boot order
- System > Processor: use 2 vCPUs at least
- Display > Screen: use 128MB at least
- connect the macOS ISO to the virtual CD-ROM drive

Finally in a shell use the following commands:
```
VBoxManage setextradata "HighSierra" "VBoxInternal/Devices/efi/0/Config/DmiSystemProduct" "MacBookPro11,3"
VBoxManage setextradata "HighSierra" "VBoxInternal/Devices/efi/0/Config/DmiSystemVersion" "1.0"
VBoxManage setextradata "HighSierra" "VBoxInternal/Devices/efi/0/Config/DmiBoardProduct" "Mac-2BD1B31983FE1663"
VBoxManage setextradata "HighSierra" "VBoxInternal/Devices/smc/0/Config/DeviceKey" "ourhardworkbythesewordsguardedpleasedontsteal(c)AppleComputerInc"
VBoxManage setextradata "HighSierra" "VBoxInternal/Devices/smc/0/Config/GetKeyFromRealSMC" 1
```

## Install macOS
Start the VM, launch the Disk Utility (you may have to select "Show All Devices" in the View menu). Select the VBOX hard drive and click Erase:
- Name: Macintosh HD
- Format: Mac OS Extended (Journaled)
- Scheme: GUID Partition Map

Click on "reinstall macOS" to start the installation. At some point the virtual machine will restart and boot once more on the installation ISO. Just shut down the VM, remove the ISO then start it again.

At this point you will see the EFI internal shell, enter the following command:
```
fs1:
cd "macOS Install Data"
cd "Locked Files"
cd "Boot Files"
boot.efi
```

Then finish the installation.

## Change the resolution
Shut down VM, exit VirtualBox then enter the following command:
```
VBoxManage setextradata "HighSierra" VBoxInternal2/EfiGraphicsResolution 1440x900
```

# macOS Security
- https://www.youtube.com/watch?v=nyey11vf2Jo
- http://newosxbook.com/index.php