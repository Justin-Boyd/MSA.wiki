## Task 1

During this practice, you will need to transition between various environments and operating systems to simulate real-world scenarios.

To navigate between these different systems, utilize the tab shortcuts located at the top of the right window. These shortcuts have been designed tro enhance your navigation efficiency, maximizing your learning experience.

Notes:

* When accessing the Windows Server system, please allow 2-3 minutes for all services lo load fully. A failure to do so may result in decreased system performance.
* When accessing the Windows Client, a network pop up window may appear. You can Ignore it or click Yes or No; this will not affect the lab.

When ready, click the Next button to proceed with the practice.

## Task 2

On the Windows Server, install Active Directory Domain Services (AD DS). Here's your condensed guide:
1. Open the Server Manager window. Please note as this is the initial boot of Server Manager, essential services may require additional time to load.
2. From the Server Manager, select Manage > Add Roles and Features.
3. In the Server Roles section, choose Active Directory Domain Services, add the required features, and start the installation.

![Task 2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%202.png)

![Task 2-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%202-2.png)

![Task 2-3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%202-3.png)

![Task 2-4](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%202-4.png)

![Task 2-5](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%202-5.png)

![Task 2-6](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%202-6.png)

![Task 2-7](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%202-7.png)

![Task 2-8](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%202-8.png)

![Task 2-9](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%202-9.png)

![Task 2-10](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%202-10.png)

![Task 2-11](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%202-11.png)

## Task 3

Promote Windows Server to a domain controller with the forest name cyber.local and the password Pa$$w0rd123. To begin, open the Server Manager dashboard on the Windows Server and look for a notification flag in the top­-right corner.

Note: After finishing this task, you might encounter a connection issue message. This issue is an anticipated behavior of the reset process. Please press the Reconnect button after a few seconds to reconnect.

We kindly ask for your patience during this lime. Please refrain from dosing the page or initiating any other actions. After completion, the system is designed to automatically re-establish the connection.

![Task 3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%203.png)

![Task 3-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%203-2.png)

![Task 3-3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%203-3.png)

![Task 3-4](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%203-4.png)

![Task 3-5](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%203-5.png)

![Task 3-6](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%203-6.png)

![Task 3-7](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%203-7.png)

![Task 3-8](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%203-8.png)

![Task 3-9](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%203-9.png)

## Task 4

On the Windows Server, open Command Prompt (CMD) and execute the ipconfig command to check the IP address of the Windows Server.

Use the shortcuts to switch to the Windows Client and navigate to the network settings of the Windows Client, then locate the adapter options where you can access the properties of Ethernet 3.

Then, adjust the DNS settings under Internet Protocol Version 4 (TCP/IPv4) and input the Windows Server IP address in the Preferred DNS server field.

![Task 4](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%204.png)

![Task 4-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%204-2.png)

![Task 4-3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%204-3.png)

![Task 4-4](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%204-4.png)

![Task 4-5](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%204-5.png)

![Task 4-6](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%204-6.png)

## Task 5

Use the shortcuts to switch to the Windows Client, and access the Rename this PC screen. From there, join the cyber.local domain. Use the provided administrator credentials: cyber\administrator with the password Pa$$w0rd123. Initiate the domain join process. After joining the domain, restart Windows Client to finalize the changes.

Please keep the computer name unchanged; only adjust the Member Of setting to the cyber.local domain. 

Note: After finishing this task, you might encounter a connection issue message. This issue ls an anticipated behavior of the reset process. Please press the Reconnect button after a few seconds to reconnect.

We kindly ask for your patience during this lime. Please refrain from dosing the page or initiating any other actions. After completion, the system is designed to automatically re-establish the connection.

![Task 5](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%205.png)

![Task 5-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%205-2.png)

![Task 5-3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%205-3.png)

## Task 6

Use the shortcuts to switch bock into the Windows Server and verify the successful integration of the Windows Client into the cyber.local domain. 

Check that Windows Client is listed under the Computers tab in Active Directory Users and Computers on the Windows Server.

![Task 6](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%206.png)

![Task 6-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Windows%20Server%20Configuration/Task%206-2.png)