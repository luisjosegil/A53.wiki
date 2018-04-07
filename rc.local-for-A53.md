su ljcd -c '/usr/bin/unzip /home/ljcd/LABO/a53.zip -d /media/ramdisk'

su ljcd -c '/bin/bash /media/ramdisk/A53/control.sh > /tmp/log.control &'

su ljcd -c '/bin/bash ~/LABO/BASH/reverse_ssh.sh> /dev/null 2>&1 &'

exit 0