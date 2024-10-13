Lab - Server Core / Remote Admin Tools

### Goals for the lab:

* Setup a Windows 2019 Server Core machine to act as a file server.  Use the command line to perform usual local tasks (change the IP, change the server name, etc).  

* Connect to the new server FS01 from AD02 using RSAT and add File Services.

Check timezone:

`tzutil /g`

### FS01 Requirements:

Setting hostname -

`netdom renamecomputer %computername% /newname:FS01-nydia`

Restart the computer

`shutdown /r /t 0`

### Creating a Group Policy

Goal:

Map the S:\ drive to the \\FS01\Sales share for all users in the the Sales-Users group

From 










