# Task 1

In the Active Directory Users and Computers on the Windows Server navigate to the cyber.local domain. From there, create a new Organizational Unit (OU) named Sales.

Note: Upon startup, the Windows Server will automatically initiate the Server Manager app. As this is the initial boot, essential services may require additional time load.

![Task 1](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Creating%20%26%20Managing%20AD%20Objects/Task%201.png)

![Task 1-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Creating%20%26%20Managing%20AD%20Objects/Task%201-2.png)

# Task 2

On the Windows Server, within the cyber.local domain's Sales OU, create three new users named Salesperson1 Salesperson2, and Salesperson3. Set their passwords to Pa$$w0rd and ensure that the option "User must change password at next logon" is unchecked.

![Task 2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Creating%20%26%20Managing%20AD%20Objects/Task%202.png)

![Task 2-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Creating%20%26%20Managing%20AD%20Objects/Task%202-2.png)

![Task 2-3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Creating%20%26%20Managing%20AD%20Objects/Task%202-3.png)

# Task 3

On the Windows Server, within the cyber.local domain, create a new group named Sales-GRP in the Sales OU.

![Task 3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Creating%20%26%20Managing%20AD%20Objects/Task%203.png)

![Task 3-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Creating%20%26%20Managing%20AD%20Objects/Task%203-2.png)

# Task 4

On the Windows Server, within the cyber.local domain and Sales OU, add the users Salesperson1 Salesperson2, and Salesperson3 to the Sales-GRP group.

![Task 4](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Creating%20%26%20Managing%20AD%20Objects/Task%204.png)

# Task 5

On the Windows Server, within the cyber.local domain and Sales OU, create a new user named Sales-Template. Set the password to Pa$$w0rd and ensure that the option "User must change password at next logon" is unchecked.

![Task 5](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Creating%20%26%20Managing%20AD%20Objects/Task%205.png)

# Task 6

On the Windows Server, within the cyber.local domain and Sales OU, configure the Sales-Template user with the following settings:
* Set Department as Sales and Company as cyber.local under the Organization tab.
* Deny logon on Sundays under the Account tab.
* Add Sales-Template to the Sales-GRP group in the Member Of tab.

Subsequently, create a new user named Salesperson4 based on the Sales-Template, with the password set to Pa$$w0rd.

![Task 6](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Creating%20%26%20Managing%20AD%20Objects/Task%206.png)

![Task 6-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Creating%20%26%20Managing%20AD%20Objects/Task%206-2.png)

![Task 6-3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Creating%20%26%20Managing%20AD%20Objects/Task%206-3.png)

# Task 7

On the Windows Server, add Salesperson1 to the Domain Admins group.

Use the shortcuts to switch to the Windows Client. Subsequently, establish a remote connection using the "Remote Desktop Connection". In the Computer field, type Windows_Client and authenticate using the credentials: username Cyber\Salesperson1 and password Pa$$w0rd.

Note: Due to the technical constraints, select RDP connection via Windows_Client to simulate a logon process to Salesperson1.

![Task 7](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Creating%20%26%20Managing%20AD%20Objects/Task%207.png)

![Task 7-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Creating%20%26%20Managing%20AD%20Objects/Task%207-2.png)