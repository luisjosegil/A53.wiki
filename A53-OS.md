# Mount ISO Image
First of all, let's see what is inside the ISO file:
fdisk -l ubuntu.iso

We need to mount the image considering an offset that is calculated in accordance to the info that fdisk presents:

In this case
>Units: sectors of 1 * 512 = 512 bytes
>Disposit.     Inicio  Start   Final Sectores  Size Id Tipo
>./ubuntu.iso1         40960  143359   102400   50M  c W95 FAT32 (LBA)
>./ubuntu.iso2        143360 7395327  7251968  3,5G 83 Linux

offset= partition_start*sector_size.
For partition 2, offset=143360*512
mount -o loop,offset=73400320 ubuntu.iso /media/iso

# Transfer ISO to SD
>sudo dd bs=4k if=ubuntu.iso of=/dev/sdb

>gunzip -c miner1.H5.iso.gz | pv > /dev/sdd

>gparted

# Ram disk

sudo mkdir /media/ramdisk

sudo chmod 777 /media/ramdisk/

/bin/mount -t tmpfs -o size=64M tmpfs /media/ramdisk

> /etc/fstab

tmpfs /tmp tmpfs defaults,nosuid 0 0

tmpfs /var/log tmpfs defaults,noatime,nosuid,mode=0755 0 0

tmpfs /media/ramdisk tmpfs defaults,noatime,nosuid,nodev,mode=1777 0 0


> rc.local commands

su ljcd -c '/usr/bin/unzip /home/ljcd/LABO/a53.zip -d /media/ramdisk'

su ljcd -c '/bin/bash /media/ramdisk/A53/control.sh > /tmp/log.control &'

su ljcd -c '/bin/bash ~/LABO/BASH/reverse_ssh.sh> /tmp/log.reverse_ssh &'

exit 0




