Lab 04 - DHCP - 9.22.24

To add a new user type `useradd bob`, `useradd fred` and then `useradd alice` to add users alice, fred and bob to the machine.


Enter in bob, fred and alices passwords by entering` passwd bob`, `passwd fred` and `passwd alice`.
Making groups and directories

Enter `groupadd management` and `groupadd marketing`, this creates the groups management and marketing.

Enter `mkdir /management` and `mkdir /marketing`, this creates the directories management and marketing.

## Adding users to groups

Adding bob and fred to marketing `usermod -G marketing fred`, `usermod -G marketing bob`

Adding alice to management `usermod -G management alice`

Making fred the owner of newproducts.txt: `chown fred newproducts.txt`

Making it so everyone else has only read permissions chmod o-r newproducts.txt

Make a file called /management/bobreview.txt.

Make it so Alice is the only one who has access to it by running chown alice bobreview.txt and then chmod g-r bobreview.txt

