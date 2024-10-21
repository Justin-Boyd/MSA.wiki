# Task 1

On the Windows Server, double-click the link Logon folder on the Desktop. Create a Welcome.bat file with the following code:
```
echo Hello %USERNAME% > %USERPROFILE%\Desktop\Welcome.txt
```

![Task 1](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/ogon%20Script%20GPO%20Configuration/Task%201.png)

# Task 2

On the Windows Server, access Group Policy Management, edit the Default Domain Policy to run the Welcome.bat script at log-on.

Note: The policy configuration can be found at User Configuration > Policies > Windows Settings > Scripts (Logon/Logoff).

Note: Upon startup, the Windows Server will automatically initiate the Server Manager app. As this is the initial boot, essential services may require additional time load.

![Task 2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/ogon%20Script%20GPO%20Configuration/Task%202.png)

# Task 3

Use the shortcuts to switch to Windows Client.

Apply the new GPO configuration and verify the changes by establishing an RDP connection using the "Salesperson1 RDP" shortcut on the Desktop, and authenticate with the password Pa$$w0rd.

Access Welcome.bat to verify that the file exists.