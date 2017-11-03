## sudo
add user to sudoers without passwd
>sudo vi /etc/sudoers
At the EOF, add:

>ljcd ALL=(ALL) NOPASSWD: ALL

## Add calc to power-up
> vi /etc/rc.local

add line:
>su ljcd -c '/bin/bash ~/LABO/A53/control.sh > /tmp/log.control &'
>su ljcd -c '/bin/bash ~/LABO/BASH/reverse_ssh.sh> /tmp/log.reverse_ssh &'
