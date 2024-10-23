hello people today we are going to be so epic and so cool and set up some stuff on our web01 VM yayyyyyy

silly pre-lab pic:

![image](https://github.com/user-attachments/assets/15f30181-a0c7-40a0-a690-24e6db6a00be)


***

Disable root login:

`vi /etc/ssh/sshd_config`

 (make sure you're going into sshD_config not ssh_config because I totally didn't do that hahaha :| )

restart sshd - 

`systemctl restart sshd`


Install httpd:



Setting up web01:

Begin by entering into the GUI

`nmtui`

use the provided information to configure everything, like this:

also don't forget to change the hostname

![image](https://github.com/user-attachments/assets/54dc1104-c41f-49f6-a05a-d027928db5e1)







