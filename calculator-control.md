## sudo
add user to sudoers without passwd
>sudo vi /etc/sudoers
At the EOF, add:
># Added by LJ
>ljcd ALL=(ALL) NOPASSWD: ALL

## Add calc to power-up
> vi /etc/rc.local
add line:
>su ljcd -c '/bin/bash ~/LABO/A53/control.sh > /tmp/log.control &'
