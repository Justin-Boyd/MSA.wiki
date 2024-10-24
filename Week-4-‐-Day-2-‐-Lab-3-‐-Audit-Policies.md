# Task 1

On the Windows Server, create a new GPO in Group Policy Objects named Audit Policy.

Note: Upon startup, the Windows Server will automatically initiate the Server Manager app. As this is the initial boot, essential services may require additional time load.

![Task 1](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Audit%20Policies/Task%201.png)

# Task 2

On the Windows Server, configure the Audit Policy as follows:
* Set the Audit object access to audit success and failure options.

Note: The policy configuration can be found at Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Audit Policy.

![Task 2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Audit%20Policies/Task%202.png)

# Task 3

On the Windows Server, link the GPO Audit Policy to the Domain Controllers OU.

![Task 3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Audit%20Policies/Task%203.png)

# Task 4

On the Windows Server, create a folder on the C drive named Audited. Share the folder with the account Salesperson1 and grant it Read and Change permissions.

![Task 4](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Audit%20Policies/Task%204.png)

# Task 5

In the same Properties window of the Audited folder, configure the shared folder to be audited as follows:
* Add the Domain Users to the Select a principal option.
* Set the Type to All and add Write permission  under Basic permissions.

Note: To access the Auditing tab, click on the Security tab and then click the Advanced button. This will open the Advanced Security Settings window, where you'll find the Auditing tab. Make sure to update the policy after making changes.

![Task 5](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Audit%20Policies/Task%205.png)

# Task 6

Use the shortcut to switch to the Windows Client and establish an RDP connection using the "Salesperson1 RDP" shortcut located on the Desktop. Authenticate using the credentials username Salesperson1 and password Pa$$w0rd. Create a text file in the shared folder you created in the previous steps, and open the file.

Note: You can access the shared folder using the Run application by entering the UNC path \\Windows_Server\Audited.

![Task 6](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Audit%20Policies/Task%206.png)

# Task 7

Use the shortcut to switch to the Windows Server and investigate the file creation and opening logs, using the Event Viewer to locate events with Event ID 4663 that were just created.

Note: Use the filter option to locate the desired Event ID.

![Task 7](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Audit%20Policies/Task%207.png)

# Task 8

On the Windows Server, edit the GPO Audit Policy to log audit successful and failed sign-in attempts.
* Set the Audit account logon events to audit success and failure options.
* Note: Don't forget to update the policy.

![Task 8](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Audit%20Policies/Task%208.png)

# Task 9

Use the shortcut to switch to the Windows Client and perform the following steps to verify the login policies were applied:
* Open an RDP connection to the Windows_Server.
* Create a failed login attempt for the Administrator user.
* Switch back to the Windows Server and locate the log entry that records the failed sign-in using the Event Viewer with Event ID 4625.

![Task 9](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Audit%20Policies/Task%209.png)