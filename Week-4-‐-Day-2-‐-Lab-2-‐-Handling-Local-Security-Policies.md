# Task 1

On the Windows Server, create a new OU named Remote Security Policies. Move the Windows_Client to the Remote Security Policies OU.

Note: Upon startup, the Windows Server will automatically initiate the Server Manager app. As this is the initial boot, essential services may require additional time load.

![Task 1](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Handling%20Local%20Security%20Policies/Task%201.png)

# Task 2

On the Windows Server, create a new GPO named Deny Remote Login that will deny the Technician from logging in to Windows_Client under Group Policy Objects and link it to the Remote Security Policies OU.

Note: The policy configuration can be found at Computer Configuration > Policies > Windows Settings > Security Settings > User Rights Assignment.

![Task 2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Handling%20Local%20Security%20Policies/Task%202.png)

![Task 2-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Handling%20Local%20Security%20Policies/Task%202-2.png)

# Task 3

Use the shortcut to switch to the Windows Client, apply the changes by running gpupdate /force, and then establish an RDP connection using the "Technician RDP" shortcut on the Desktop. Authenticate with the password Aa123456!@.

Note: You should receive the following message: "To sign in remotely, you need the right to sign in through Remote Desktop Services.".

![Task 3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Handling%20Local%20Security%20Policies/Task%203.png)