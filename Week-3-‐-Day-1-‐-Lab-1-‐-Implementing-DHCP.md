# Task 1

Install the DHCP Server role:
1. On the Server Manager window, select Manage > Add Roles and Features.
2. In the Server Roles Section, choose DHCP Server, add the required features, and start the installation.
3. Click the "Continue" button when the Validation Result pop-up message appears. Keep in mind that this message is a result of technical limitation and won't affect your ability to successfully complete the lab.

Note: Upon startup, the Windows Server will automatically initiate the Server Manager app. As this is the initial boot, essential services may require additional time load.

![Task 1](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Implementing%20DHCP/Task%201.png)

![Task 1-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Implementing%20DHCP/Task%201-2.png)

# Task 2

Authorize the DHCP Server. After installing the DHCP role, wait until you receive a notification in the Notifications panel (top-right flag icon) of the Server Manager dashboard.

![Task 2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Implementing%20DHCP/Task%202.png)

# Task 3

Add and activate a new IPv4 scope. This scope, named Cyber Scope, will govern a particular IP address range. The necessary details and settings for the scope are provided below.
* Scope Name: Cyber Scope
* IP address range: 192.168.0.1-192.168.0.200
* Subnet Mask: 255.255.255.0
* Exclusions: 192.168.0.1-192.168.0.10
* Lease Duration: 7 days
* DHCP Options: Parent domain is cyber.local, with an IP address of 192.168.0.1
* Click the "Yes" button when the following pop-up message appears: "192.168.0.1 is not a valid DNS address, do you still want to add it?". Keep in mind this message is due to technical limitations and won't affect your ability to successfully complete the lab.
* Verification: Confirm the new scope's activation

Note: For proper DHCP scope configuration, use the ipconfig command and adapt the scope to the machine's network setup. Please keep in mind that this can vary based on different network setups.

![Task 3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Implementing%20DHCP/Task%203.png)

![Task 3-1](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Implementing%20DHCP/Task%203-1.png)

![Task 3-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Implementing%20DHCP/Task%203-2.png)

![Task 3-3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Implementing%20DHCP/Task%203-3.png)

![Task 3-4](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Implementing%20DHCP/Task%203-4.png)

![Task 3-5](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Implementing%20DHCP/Task%203-5.png)

![Task 3-6](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Implementing%20DHCP/Task%203-6.png)