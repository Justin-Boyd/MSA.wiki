# Task 1

On the Windows Server, access Group Policy Management, edit the Default Domain Policy, and disable automatic updates.

Note: The policy configuration can be found at Computer Configuration > Policies > Administrative Templates > Windows Components > Windows Update.

Note: Upon startup, the Windows Server will automatically initiate the Server Manager app. As this is the initial boot, essential services may require additional time load.

![Task 1](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Set%20up%20Group%20Policy%20for%20Chrome%20Browser/Task%201.png)

# Task 2

Use the shortcuts to switch to the Windows Client and verify the Configure Automatic Updates policy was applied by trying to run Check for updates.

![Task 2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Set%20up%20Group%20Policy%20for%20Chrome%20Browser/Task%202.png)

# Task 3

Create a new GPO under cyber.local Domain called Chrome Settings using the template located at C:\policy_templates\windows\adm\en-us.

Note: The policy configuration can be found at User Configuration > Policies > Administrative Templates > Add/Remove Templates.

![Task 3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Set%20up%20Group%20Policy%20for%20Chrome%20Browser/Task%203.png)

![Task 3-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Set%20up%20Group%20Policy%20for%20Chrome%20Browser/Task%203-2.png)

# Task 4

On the Windows Server, configure the template policy to meet the following requirements:
1. Disable Incognito mode.
2. Block downloads.
3. Block access to https://www.google.com

Note: The policy configuration can be found at Computer Configuration > Policies > Administrative Templates > Classic Administrative Templates (ADM) > Google > Google Chrome.

![Task 4](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Set%20up%20Group%20Policy%20for%20Chrome%20Browser/Task%204.png)

![Task 4-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Set%20up%20Group%20Policy%20for%20Chrome%20Browser/Task%204-2.png)

![Task 4-3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Set%20up%20Group%20Policy%20for%20Chrome%20Browser/Task%204-3.png)

# Task 5

Use the shortcuts to switch to the Windows Client and establish an RDP connection using the "Salesperson1 RDP" shortcut on the Desktop.

Verify the previously configured policies by:
1. Browser to https://www.google.com and verify that access is blocked.
2. Access the "Zoom" website using the shortcut located on your desktop and try to download the app.
3. Try to open Incognito mode via the Chrome Settings menu.

![Task 5](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Set%20up%20Group%20Policy%20for%20Chrome%20Browser/Task%205.png)

![Task 5-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Set%20up%20Group%20Policy%20for%20Chrome%20Browser/Task%205-2.png)