# Task 1

Use the shortcuts to switch to the Windows Client and check the IP address using the ipconfig command. Switch to the Windows Server and create a new DNS 'A' record called test-client. This 'A' record will be associated with the IP address of the Windows Client. Specifically, you will add this record within the cyber.local forward lookup zone using the DNS service.

Note: Upon startup, the Windows Server will automatically initiate the Server Manager app. As this is the initial boot, essential services may require additional time load.

![Task 1](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Configuring%20DNS/Task%201.png)

![Task 1-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Configuring%20DNS/Task%201-2.png)

![Task 1-3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Configuring%20DNS/Task%201-3.png)

# Task 2

Use the shortcuts to switch to the Windows Client.

In the CMD window, utilize the nslookup command to verify the successful creation and configuration of the new 'A' record.

![Task 2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Configuring%20DNS/Task%202.png)

# Task 3

Use the shortcuts to switch to the Windows Server.

Using DNS management, establish a new CNAME record labeled my-favorite-client and associate it with the FQDN test-client.cyber.local.

![Task 3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Configuring%20DNS/Task%203.png)

![Task 3-1](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Configuring%20DNS/Task%203-2.png)

# Task 4

Use the shortcuts to switch to the Windows Client.

Open the Command Prompt (CMD) and utilize nslookup command to validate the my-favorite-client CNAME record.

![Task 4](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Configuring%20DNS/Task%205.png)