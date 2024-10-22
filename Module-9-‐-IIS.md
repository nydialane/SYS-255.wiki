hello people today we are going to be doing an epic hack called installing IIS on our web servers! so epic and sooooo cool


***


### Part 1:

![image](https://github.com/user-attachments/assets/a32c9f6a-c5b3-4226-8f62-f27b1d4304ad)

In Server Manager on AD click "2: Add roles and features"

This can also be accessed using the "Manage" tab in the top right then clicking "Add roles and features"

![image](https://github.com/user-attachments/assets/e83b8fc7-e3b8-41bc-8303-dd56914af58b)

Continue with the default settings until you get to the server selection page, choose AD. Then on the server roles tab add Web Server (IIS).



Continue with all the default settings and install. 

While downloading, boot up wks because we will be using it to verify IIS was installed successfully. 

_the VMs were being very slow for me :(_


![image](https://github.com/user-attachments/assets/ee92c38e-fa13-474a-a484-4f968d3c93ee)

On wks, search http://<yourip> which should result in the IIS welcome page!









