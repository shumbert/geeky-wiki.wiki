# Install Chinese fonts
Tested on Ubuntu 14.04:
```
sudo apt-get install fonts-wqy-zenhei
```

# Secure boot and 3rd party modules
When you install a 3rd party module on a secure-boot enabled ubuntu machine:
- to permit use of third-party drivers, a new machine-owner key has been generated (MOK) and needs to be enrolled in the system firmware
- you must choose a password now and confirm that same password at next boot in both the "Enroll MOK" and "CHange Secure boot state"
- if password is not confirmed, ubuntu will boot but any third-party modules won't be loaded