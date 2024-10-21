# Task 1

On the Windows Server, open the Group Management, and create a new GPO called Disable Control Panel under the Sales OU folder.

Note: Upon startup, the Windows Server will automatically initiate the Server Manager app. As this is the initial boot, essential services may require additional time load.

![Task 1](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Basic%20GPO%20Configuration/Task%201.png)

![Task 1-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Basic%20GPO%20Configuration/Task%201-2.png)

# Task 2

Edit the Disable Control Panel GPO to restrict access to the Control Panel and PC settings.

Note: The policy configuration can be found at User Configuration > Policies > Administrative Templates > Control Panel.

![Task 2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Basic%20GPO%20Configuration/Task%202.png)

![Task 2-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Basic%20GPO%20Configuration/Task%202-2.png)

![Task 2-3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Basic%20GPO%20Configuration/Task%202-3.png)

# Task 3

Create a new GPO titled Disable CMD. This GPO should be linked under the Sales OU folder. Afterward, configure the GPO to disallow users from accessing the command prompt (CMD).

Note: The policy configuration can be found at User Configuration > Policies > Administrative Templates > System.

![Task 3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Basic%20GPO%20Configuration/Task%203.png)

# Task 4

Create a new GPO titled Disable Registry Editor. This GPO should be linked under the Sales OU folder. Afterward, configure the GPO to prevent users from accessing the registry.

Note: The policy configuration can be found at User Configuration > Policies > Administrative Templates > System.

![Task 4](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Basic%20GPO%20Configuration/Task%204.png)

# Task 5

Create a new GPO titled Disable Recycle Binr. This GPO should be linked under the Sales OU folder. Afterward, configure the GPO to disable the recycle bin icon from the desktop.

Note: The policy configuration can be found at User Configuration > Policies > Administrative Templates > Desktop.

![Task 5](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Basic%20GPO%20Configuration/Task%205.png)

# Task 6

Use the shortcuts to switch to the Windows Client, open the CMD, and execute the command gpupdate /force. Subsequently, establish an RDP connection using the "Salesperson1 RDP" shortcut located on the Desktop. Authenticate using the credentials: username Salesperson1 and password Pa$$w0rd. Post-connection, ensure the application of the following GPO configurations:
1. Absence of the Recycle Bin icon on the Desktop.
2. Disabled access to CMD.
3. Restricted access to the registry.
4. Inaccessibility to the control panel.

Opt for an RDP connection over local login to the Salesperson1 account due to the specific technical constraints.

![Task 6](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Basic%20GPO%20Configuration/Task%206.png)

![Task 6-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Basic%20GPO%20Configuration/Task%206-2.png)

![Task 6-3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Basic%20GPO%20Configuration/Task%206-3.png)

![Task 6-4](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Basic%20GPO%20Configuration/Task%206-4.png)