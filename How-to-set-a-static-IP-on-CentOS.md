1. Check if you have IP already set

`ifconfig`

2. enter the nmtui

`nmtui`

3. edit the connection by moving with the arrow keys and hitting enter

4. enter the ethernet

5. move down and hit enter on "IPv4"

6. change IPv4 to "Manual"

7. move over to "Show" and hit enter

8. enter the address - MUST PUT THE CIDR NOTATION

`10.0.5.3/24`

9. add the "Gateway"

`10.0.5.2`

10. add the "DNS Server"

`10.0.5.2`

11. add the Domain Controller

`nydia.local`

12.  make sure there is an X on "Automatically Connect"

13. Exit to the main menu

         If you need to you can set the host name from the nmtui

14. Check that things are configured correctly

`ifconfig`

- if there's no IP address then do <systemctl restart network>





