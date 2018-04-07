Edit /etc/fstab file:


tmpfs /tmp tmpfs defaults,nosuid 0 0

tmpfs /var/log tmpfs defaults,noatime,nosuid,mode=0755 0 0

tmpfs /media/ramdisk tmpfs defaults,noatime,nosuid,nodev,mode=1777 0 0