# Task 1

On the Windows Server, create folders and files as instructed:
* Create a folder named Resource in the Local Disk (C:) and share it with Everyone.
* Inside Resource, create two subfolders named Sales and Workers.
* In Sales, create a text document named ForSalesPersonnel.txt.
* In Workers, create a text document named ForWorkersPersonnel.txt.

Note: Upon startup, the Windows Server will automatically initiate the Server Manager app. As this is the initial boot, essential services may require additional time load.

![Task 1](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Share%20%26%20Permissions/Task%201.png)

![Task 1-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Share%20%26%20Permissions/Task%201-2.png)

![Task 1-3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Share%20%26%20Permissions/Task%201-3.png)

# Task 2

Use the shortcuts to switch to Windows Client. Establish an RDP connection using the "Salesperson1 RDP" shortcut on the Desktop, and authenticate with the password Pa$$w0rd. Then, use the UNC path \\Windows_Server to access the shared resource folder through the Run window. Verify that you can see and access the Resource folder.

![Task 2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Share%20%26%20Permissions/Task%202.png)

![Task 2-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Share%20%26%20Permissions/Task%202-2.png)

# Task 3

On the Windows_Client, use the Command Prompt (CMD) and the net command to map a network drive to the Resource folder with the following requirements:
* Use the UNC path.
* Assign the letter S to the network drive.
* Configure the mapped drive to persist across system reboots.
* Verify that the shared drive was created.

![Task 3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Share%20%26%20Permissions/Task%203.png)

![Task 3-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Share%20%26%20Permissions/Task%203-2.png)

# Task 4

Use the shortcut to switch to the Windows Server. Modify the Security permissions for the Sales folder as follows:
* Restrict access to only the user Salesperson1.
* Assign Salesperson1 the Modify permissions.
* Disable the inheritance option to remove any other permissions.

To verify the changes, use the shortcut to switch to the Windows Client, connect via RDP using the "Salesperson1 RDP" shortcut on the Desktop, and attempt to access the Sales Folder.

![Task 4](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Share%20%26%20Permissions/Task%204.png)

# Task 5

Use the shortcut to switch to the Windows Server. Modify the Security permissions for the Workers folder as follows:
* Restrict access to only the user Worker1.
* Assign Worker1 the Modify permissions.
* Disable the inheritance option to remove any other permissions.

To verify the security configurations, use the shortcut to switch to the Windows Client, exit from Salesperson1, establish an RDP connection using the "Worker1 RDP" shortcut on the desktop and authenticate with the password Pa$$w0rd. Verify the Sales folder is now invisible to Worker1, but you should have access to the Workers folder.

![Task 5](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Share%20%26%20Permissions/Task%205.png)

![Task 5-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Share%20%26%20Permissions/Task%205-2.png)

# Task 6

On the Windows Client, exit from Worker1, establish an RDP connection using the "Salesperson1 RDP" shortcut on the desktop and authenticate with the password Pa$$w0rd. Verify the Workers folder is now invisible to Salesperson1, but you should have access to the Sales folder.

![Task 6](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Share%20%26%20Permissions/Task%206.png)