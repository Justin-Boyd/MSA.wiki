# Task 1

Use the Get-WindowsFeature Powershell command to determine if Bitlocker is installed on the Windows Server.

Note: Upon startup, the Windows Server will automatically initiate the Server Manager app. As this is the initial boot, essential services may require additional time load.

![Task 1](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Bitlocker/Task%201.png)

# Task 2

Locate the "Disk Management" shortcut on your desktop. This shortcut provides quick access to the Disk Management tool. Proceed to establish a new storage area by creating a New Simple Volume with a size of 200MB using the available unallocated space. Assign the drive letter D to this newly formed storage volume.

![Task 2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Bitlocker/Task%202.png)

![Task 2-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Bitlocker/Task%202-2.png)

![Task 2-3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Bitlocker/Task%202-3.png)

# Task 3

Navigate to the newly created Drive D and create a new folder named Secret.

![Task 3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Bitlocker/Task%203.png)

# Task 4

Activate Bitlocker and use it to encrypt the D drive based on the following instructions:
1. Use the following password: Pa$$w0rd.
2. Save the recovery key locally as a PDF in the Documents folder under the recover-key name.
3. Follow the Bitlocker Drive Encryption wizard, select Encrypt used disk space only, and click Next.
4. When prompted, select New encryption mode and click Next.
5. Restart the system to begin the encryption.

Note: After finishing this task, you might encounter a connection issue message. The issue is an anticipated behavior of the reset process. We kindly ask for your patience during this time. Please refrain from closing the page or initiating any other actions. After completion, the system is designed to automatically re-establish the connection.

![Task 4](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Bitlocker/Task%204.png)

# Task 5

Confirm if the Bitlocker encryption procedure has been successfully implemented on the D drive.

![Task 5](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Bitlocker/Task%205.png)