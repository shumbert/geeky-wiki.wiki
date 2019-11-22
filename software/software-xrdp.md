# Setup
The following is for setting up a VPS with xrdp and xfce4. First install packages:
```
sudo tasksel install xfce-desktop
sudo apt install xrdp xorgxrdp
sudo systemctl stop lightdm
sudo systemctl disable lightdm
```

Edit /etc/xrdp/startwm.sh:
```
#test -x /etc/X11/Xsession && exec /etc/X11/Xsession
#exec /bin/sh /etc/X11/Xsession
startxfce4
```

Edit /etc/X11/Xwrapper.conf:
```
allowed_users=anybody
```

And finally reboot.

**Note:** Xwrapper.config may be overwritten when updating Xorg packages. If configuration is back to default(allowed_users=console), you just see a blank screen after logging in and eventually an error message. Restore the config to fix this.

# Remmina
To connect to xrdp from remmina, make sure the following option is enabled in the advanced settings:
- Glyph Cache
