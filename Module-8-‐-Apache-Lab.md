hello people today we are going to be so epic and so cool and set up some stuff on our web01 VM yayyyyyy

silly pre-lab pic:

![image](https://github.com/user-attachments/assets/15f30181-a0c7-40a0-a690-24e6db6a00be)


***

_**MAKE SURE YOU CHANGE WEB01 TO YOUR LAN VIA VCENTER **_

### Disable root login:

`vi /etc/ssh/sshd_config`

 (make sure you're going into sshD_config not ssh_config because I totally didn't do that hahaha :| )

change the PermitRootLogin to no like so:

![image](https://github.com/user-attachments/assets/7ddea2e1-2222-48a0-9f88-2ab8b3769565)

restart sshd - 

`systemctl restart sshd`



### Install httpd:

update everything!

`dnf update -y`

then install it :)

`dnf install httpd -y`

start httpd

`systemctl start httpd`

enable the httpd on boot 

`systemctl enable httpd`

open the firewall to HTTP traffic

`firewall-cmd --permanent --add-service=http`

`firewall-cmd --reload`

make sure httpd is running

`systemctl status httpd`

### Setting up web01:

Begin by entering into the GUI

`nmtui`

use the provided information to configure everything, like this:

also don't forget to change the hostname

![image](https://github.com/user-attachments/assets/75db44bf-323c-4139-bdea-ef9865050b9c)

restart the network

`systemctl restart NetworkManager.service`


### joining the AD domain









