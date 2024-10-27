# Powershell Fundamentals

## What is Powershell?

PowerShell is a Microsoft command-line interface (CLI) used for task automation, configuration management, and script creation. It provides full access to the system, including Active Directory, for the performance of administrative tasks. PowerShell includes a dynamic scripting language.

## Powershell vs CMD

Powershell
* Task-based command-line interface and scripting environment.
* Powerful functions called cmdlets.
* Object-oriented.
* Supports batch and PowerShell commands.

CMD
* Command-line interpreter for Windows.
* Older batch language with standard functions.
* String-based.
* Only interprets batch commands.


PowerShell excels in scripting, boasting advanced features, object-oriented power, and deep system integration. CMD, conversely, offers a simpler, less versatile command-line interface with limited scripting capabilities. Choose PowerShell for intricate automation, system admin, and management tasks, while CMD suits basic operations and legacy compatibility. In cybersecurity, PowerShell automates security event log monitoring, aiding proactive detection and response to security incidents.

## Benefits of Using Powershell

Using PowerShell for system administration tasks offers several benefits:
1. Automation: Streamlines tasks like user management and software deployment.
2. Rich Command Set: Simplifies complex operations with built-in cmdlets.
3. Extensibility: Customization for specific organizational needs.
4. Integration: Works seamlessly with system components, enhancing system management.
5. Remote Administration: Facilitates remote management across distributed environments.

## Powershell Limitations

PowerShell also has certain limitations:
1. Learning Curve: Requires familiarity with scripting concepts, syntax, cmdlets, and best practices.
2. Compatibility: Limited support in some legacy systems, necessitating alternative tools.
3. Execution Policy: Enforces security policies, which may restrict script execution, demanding policy management.
4. Task Complexity: Overkill for simple tasks; Command Prompt or GUls may be more suitable.
5. Security: Requires careful access control, execution policy management, and adherence to security best practices to mitigate risks.

## Powershell Versions

* Powershell 1.0 - Optional component for Win XP SP2, Vista, and Win Server 2003.
* Powershell 2.0 - Language and API changes, 240 new cmdlets; Windows 7 and Windows Server 2008 R2 OS.
* Powershell 3.0 - Part of Windows Framework 3.0, Windows 8, and Windows Server 2012.
* Powershell 4.0 - New default execution policy and PipelineVariable switch; Windows 8.1 and Windows Server 2012 R2.
* Powershell 5.0-5.1 - PowerShell class definitions (properties, methods); Two editions: Deskto□ and Core (5.1).
* Powershell Core 6.0-6.2 - Cross-platform: Windows, macOS, and Linux. Supported by Visual Studio Code (VS Code).
* Powershell 7.x - Cross-platform: Windows, macOS, and Linux. Supported by VS Code. 

## Powershell Core 6.x & 7.x

* Cross-platform (Windows, Linux, and macOS).
* Open-source.
* Requires download and is installed separately.
* powershe/1.exe was changed to pwsh.exe.
* Not supportedinlSE.
* Supported by VS Code.

## Consider the Real World Scenario

* Which other automated scripts might be beneficial to create for HIM Corp. using PowerShell?
* Should all network users have access to PowerShell? Why or why not?

## Knowledge Check

PowerShell is backwards compatible with CMD, meaning you can run regular commands in PowerShell that you can run in CMD.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* PowerShell automates tasks, config management, scripting, full system access.
* PowerShell offers task-based, object-oriented CLI with cmdlets.
* PowerShell provides automation, rich cmd set, extensibility, integration, and remote admin.
* PowerShell's limitations include learning curve, compatibility issues, execution policies, complexity, and security concerns.
* PowerShell 7: Open-source, cross-platform tool (Windows, Linux, macOS), installed separately as pwsh.exe, not supported in ISE but works in VS Code.

# Powershell Practice

## Getting Started With Powershell

The basic PowerShell syntax is VERB-NOUN. Verbs include Get, Set, Add, Clear, Write, and Read. Nouns can refer to items such as files or servers. Run Get-Command to see all available commands. The Tab key automatically completes cmdlets, filenames, variables, and parameters.

![Getting Started With Powershell](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Getting%20Started%20With%20Powershell.png)

## Get-Help

The Get-Help cmdlet provides information concerning PowerShell commands. Syntax:Get-Help [cmdlet]. Update-Help updates the help files. Help can be extended by using parameters such as:
* -examples
* -detailed
* -full
* -online

![Get-Help](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Get-Help.png)

## Execution Policies

Execution policies govern the loading of configuration files (such as PowerShell profiles) and run scripts. They also enforce digital signatures for scripts before they are run. PowerShell has seven execution policy modes. Policies can be bypassed by using: 
* Set-ExecutionPolicy -exec bypass

![Execution Policies](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Execution%20Policies.png)

## Output-Filtering

Information can be filtered by using parameters. Chaining commands together with the pipe operator ("I") causes the output of the command to be the input of the next command. The Where-Object cmdlet selects objects with specific property values from a collection of objects.

![Output-Filtering](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Output-Filtering.png)

## Additional Useful Output-Filtering

The Format-Table cmdlet allows users to choose what is selected from the table and printed to the screen.

![Additional Useful Output-Filtering](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Additional%20Useful%20Output-Filtering.png)

The New-Item cmdlet is used to create system files, directories, and other items.

![Additional Useful Output-Filtering](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Additional%20Useful%20Output-Filtering%202.png)

## Additional Useful Commands

* Get-ChildItem - Get-Childltem [-Path] <String> - Lists files and directories in the specified path.
* Get-Alias cd - Get-Alias cd - Retrieves the alias for the 'cd' command (change directory).
* Set-Location Documents - Set-Location [-Path] <String> - Changes the current location to the 'Documents' folder.
* Set-Location Myfiles - Set-Location Myfiles - Changes the current location to the 'Myfiles' directory.
* Get-Content Powerfile.txt - Get-Content [-Path] <String> - Retrieves the content of the 'Powerfile.txt' file.
* Clear-Content Powerfile.txt - Clear-Content [-Path] <String> - Clears the content of the 'Powerfile.txt' file.
* Set-Location .. - Set-Location [-Path] <String> - Moves up one level in the directory structure.
* Remove-Item Myfiles -recurse - Remove-Item [-Path] <String> [-Recurse] - Deletes the 'Myfiles' directory and its contents.
* Get-Process | Select-Object -first 5 - Get-Process | Select-Object [-First] <Int> - Retrieves information about the first five running processes.
* Get-Process | Select-Object -Property Name, Id - Get-Process | Select-Object [-Property] <String[]> - Retrieves process information including the Name and ID.

## Powershell ISE

Integrated Scripting Environment (ISE) is included in the Windows OS. It simplifies scripting and debugging. ISE's script file extension is '.ps1'. You can use any text editor tool or software to write PowerShell cmdlet functions. The environment allows testing via scripts. In the following example, the script tests communication with computer objects. 

![Powershell ISE](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Powershell%20ISE.png)

## Consider the Real World Scenario

* In the context of HIM Corp's security enhancement strategy, how does PowerShell contribute to the company's efforts to maintain a proactive stance on security events?
* Where would you keep the security logs that were generated by the PowerShell scripts?

## Knowledge Check

PowerShell can be used with which OS?

A. Windows

B. macOS

C. Linux

D. Cisco IOS

<details><summary>Answer</summary>
  <pre>
  A, B, & C
  </pre>
</details>

## Summary

* Get-Command lists commands that can be used in PowerShell.
* Get-Help cmdlet can be used to learn more information about a cmdlet.
* Using I (pipe) causes the output of the command to be the input of the next command.

# File Sharing

Server Message Block (5MB) is a network protocol for sharing files, printers, and resources among multiple users. It is commonly used in Microsoft Windows but is also supported on other platforms. SMB uses port 445.

## Key Aspects and Features

* File and Print Sharing - Enables remote access to shared files and printers, fostering collaboration and resource management.
* Client-Server Model - Clients access shared resources on a server, which responds to requests for file access, printing, and services.
* Authentication and Access Control - Secures resources with various authentication methods. Valid credentials are required for access, and access control lists (ACLs) manage user/group permissions.
* Name Resolution - Utilizes NetBIOS or DNS for server/resource location. NetBIOS converts names to IP addresses, while DNS resolves FQDNs to IPs.
* Security and Encryption - Ensures data protection with SMB signing, encryption, and more. Signing validates message integrity, and SMB/TLS encrypts data.
* Version Evolution - Enhanced performance, security, and features in SMB versions like SMB 1 (CIFS), SMB2, SMB2.1, SMB3, and SMB3.1. Latest versions are recommended for improved security and performance.
* Support for Distributed File System - Allows administrators to view shared folders across multiple servers using distributed file systems (DFS). This allows load balancing, fault tolerance, and transparent file access across servers.
* Cross-Platform Support - Now supported by various operating systems and network-attached storage (NAS) devices. This cross-platform support enables interoperability between Windows, macOS, Linux, and other systems.

## Defaults in SMB

Default administrative shared folders:
* Admin$
* C$

Default domain controller shared folders:
* SYSVOL
* NETLOGON

Overall, SMB enables seamless file sharing, resource access, and collaboration in networks, boosting productivity and efficient data sharing across devices.

## The \ Backslash

Backslashes (\) play a significant role in representing the path to a shared resource in a network. In the context of file sharing using the SMB protocol, backslashes are used to specify the location of a shared resource on a remote server.

## Use of \ Backslashes

Backslashes create the path to a shared resource, enabling users to access files and folders located on remote servers within a network. Here's how backslashes are utilized in a path to a shared resource:
* Double Backslashes: A path to a shared resource begins with two backslashes(\\). For example: \\servername\sharedfolder represents a shared folder named 
"sharedfolder" on a server named "servername."
* Server Name: Following the initial double backslashes, the server name identifies the computer or device hosting the shared resource. It can be an IP address (e.g., \\ 192.168.1.100) or a hostname (e.g., \\fileserver).
* Shared Folder Name: After specifying the server name, a single backslash (\) is used to separate it from the shared folder name. The shared folder name indicates the specific folder being shared on the server.

## \ Backslash Example

If a user wants to access a file named "document.docx" within a shared folder named "SharedDocs" on a server named "FileServer," the path would be:
* \\FileServer\SharedDocs\document.docx

Note: The use of backslashes as path separators is specific to Windows and SMB-based file sharing. Other operating systems and protocols may utilize different conventions for representing paths and shared resources.

## File Sharing in Windows

In Microsoft Windows, there are several file sharing methods and commands available to facilitate the sharing of files and folders between computers on a network. You will learn about some of the file sharing methods and commands commonly used in Microsoft Windows. The specific commands and methods available may vary depending on the Windows version and configuration.

## Shared Folders (SMB/CIFS)

* Method - Shared folders allows users to share specific folders on their computers with other users on the network using the SMB protocol, also known as Common Internet File System (CIFS).
* Command - net share - This command enables users to create, modify, or delete shared folders from the command prompt.
* Example - The following command creates a new shared folder with the name "ShareName" pointing to "C:\Path\To\Folder"

![Shared Folders (SMB/CIFS)](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Shared%20Folders.png)

## Advanced Sharing (SMB)

* Method - Advanced Sharing provides more control and customization options for sharing folders and resources. It allows users to set specific permissions, access levels, and share additional resources, such as printers.
* Command - net use - Additionally, you can use the net use command to connect to shared folders from the command prompt.
* Example - The following command maps the shared folder "ShareName" on "ComputerName" as the Z: drive.

![Advanced Sharing (SMB)](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Advanced%20Sharing.png)

## OneDrive

* Method - OneDrive is a cloud-based storage and file sharing service provided by Microsoft. It allows users to store files in the cloud and share them with others by generating sharing links or by inviting specific people to access the files.
* Command  -OneDrive is typically accessed through the Windows File Explorer or the OneDrive desktop application, rather than using specific commands.

## Powershell Commands

* Method - PowerShell provides various commands for managing file sharing in Windows. Users can use cmdlets such as New-SmbShare, Get-SmbShare, and Remove-SmbShare to create, retrieve information about, and remove shared folders programmatically using PowerShell.
* Command - PowerShell commands are executed within the PowerShell environment or through PowerShell scripts.

![Powershell Commands](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Powershell%20Commands.png)

## Consider the Real World Scenario

* Would you use authentication and access control at HIM Corp. for file and print sharing?Why or why not?
* Is the advanced sharing method with SMB necessary in a controlled environment?Explain your reasoning.

## Knowledge Check

In Windows, which of the following slash options is used to indicate a shared server name path?

A. \

B. \\

C. /

D. //

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

## Summary

* SMB is a network protocol used to share printers, files, and other communication between systems in a network.
* The use of the backslash represents a path to a shared resource in a Windows network.
* There are several methods which can be used to share files within a Windows environment, such as shared folders, PowerShell, OneDrive, and Advanced Sharing, with permissions and set access levels set.

# New Technology File System (NTFS) Permissions

## File Systems in Windows

NTFS (New Technology File System) and FAT (File Allocation Table) are two file systems used in Windows OSs. While both serve the purpose of organizing and managing files on a disk, they differ significantly in terms of features, capabilities, and compatibility.

## FAT vs NTFS

FAT
* Basic file system.
* Maximum file size: 4 GB.
* Does not support encryption.
* Only offers network security.
* Does not support fault tolerance.

NTFS
* Provides auditing and journaling.
* Maximum file size: 16 GB.
* Supports encryption.
* Supports local and network security.
* Supports fault tolerance.

## New Technology File System Permissions

NTFS permissions are access controls provided by the Windows OS for files and folders stored on NTFS-formatted drives. NTFS permissions allow administrators to define and manage access rights to files and folders at a granular level, specifying which users or groups can perform certain actions on the resources. These permissions provide a powerful mechanism for controlling security and ensuring data confidentiality, integrity, and availability.

## NTFS Permission Levels

NTFS permissions include several levels that define the type of access a user or group has to a file or folder:
* Full Control: Provides complete control over the file or folder, including the ability to modify permissions, delete, and take ownership.
* Modify: Allows users to read, write, modify, and delete files and subfolders within a folder. Users cannot change permissions or take ownership.
* Read and Execute: Permits users to view and run executable files and read the content of files and folders.
* Read: Grants users the ability to read the content of files and folders, but not modify or delete them.
* Write: Allows users to create, modify, and delete files within a folder, but they cannot view or modify the folder's content.

## NTFS Special Permissions

In addition to the basic permission levels, NTFS also offers special permissions that provide fine-grained control over specific actions. Special permissions include:
* List Folder Contents: Allows users to view the contents of a folder.
* Read Attributes: Permits users to view the attributes (e.g., read-only, hidden) of a file or folder.
* Create Files/Write Data: Enables users to create new files and write data into existing files.
* Delete Subfolders and Files: Allows users to delete subfolders and files within a folder.
* Take Ownership: Provides the ability to take ownership of a file or folder, allowing the user to change its permissions.
* Traverse Folder/Execute File: Enables users to navigate through folders to access subfolders and run executable files.
* Full Control (special permission): Combines all permission levels, granting complete control over the file or folder.

## Inheritance, Explicit, and Deny Permissions

* Inheritance Permission  - NTFS permissions can be inherited from parent folders. When a folder inherits permissions, it receives the same access rights as its parent by default. This allows for efficient management of permissions across multiple files and folders.
* Explicit Permission - Explicit permissions are those that are directly assigned to a file or folder, overriding any inherited perm1ss1ons. Explicit permissions provide more specific control over access rights.
* Deny Permissions - Deny permissions explicitly deny access to a file or folder, even if other permissions would otherwise allow it. Deny permissions take precedence over all other permissions.

## NTFS Access Control Lists (ACLs)

NTFS permissions are stored in Access Control Lists (AC Ls) containing user and group entries and permission settings. Each file or folder has its own ACL that lists the permissions for that resource. To prevent unauthorized access and maintain security, NTFS permissions must be planned and managed carefully. To keep file systems secure, permissions should be reviewed and audited often.

## Permission Assignment Process

1. Go to the file or folder to which you want to assign NTFS permissions.
2. Open the properties tab by right-clicking the file or folder and selecting "Properties" from the context menu.
3. In the Properties dialog box, navigate to the "Security" tab.
4. Review the existing permissions listed in the "Group or user names" section.
5. To add or modify permissions, click on the "Edif' or "Advanced'' button (depending on your Windows version).
6. Click on the "Add'' button to select the users or groups to whom you want to assign permissions.

![Permission Assignment Process](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Permission%20Assignment%20Process.png)

7. For each selected user or group, choose the permission level from the available options.
8. Click "Apply'' to save changes.
9. Review the updated permissions in the Security tab to ensure they reflect the desired access rights.
10. (Optional) If the file or folder inherits permissions from its parent folder, you may need to adjust the inheritance settings or remove specific inherited permissions as required.

![Permission Assignment Process](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Permission%20Assignment%20Process%202.png)

## Assigning Permissions

Using these steps, NTFS permissions can be assigned to files and folders, controlling who can access, modify, or execute them. It's important to carefully consider the assigned permissions to maintain security and protect sensitive data. Remember that deny permissions override grant permissions.

## Permission Hierarchy

Users are always granted the most restrictive permissions when the two methods (NTFS and advanced sharing) are used together. Review the illustration to explore how users are granted the most restrictive permissions using the two methods.

![Permission Hierarchy](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Permission%20Hierarchy.png)

## Consider the Real World Scenario

* Which level of permissions would you grant regular users at HIM Corp?
* Which group at HIM Corp would have the highest level of permissions?

## Knowledge Check

An administrator can change permissions to which of the following:

A. Modify

B. Execute

C. Read

D. Full Control

E. All of the above

<details><summary>Answer</summary>
  <pre>
  E
  </pre>
</details>

## Summary

* NTFS permissions are used to control access to files and folders within Windows.
* There are several different levels of permissions, including read, write, execute, modify, and full control.
* Permissions can be adjusted based on different users or groups.

# Distributed File System (DFS)

DFS stands for distributed file system. It is a feature that allows users to organize and manage multiple shared folders across a network as a single logical namespace. DFS helps to simplify file and folder access and provides fault tolerance and load balancing. DFS consists of two main roles:
* DFS Namespace
* DFS Replication

## DFS Namespace

DFS Namespace allows users to create a logical hierarchy of folders and links to manage multiple shared folders as a unified namespace. It provides a unified view of multiple file shares located on different servers as a single directory tree. With DFS Namespace, users can abstract the physical location of files and folders, making file system navigation easier. It allows users to organize file shares by business needs or geography, regardless of the server hosting them.

## DFS Namespace Key Components

* Root - The root folder serves as the entry point for accessing the shared folders. It can be named according to user preference and typically represents a logical grouping of shared resources.
* Folders - Users can create multiple folders that rep resent shared folders or other logical divisions. These folders can be named based on the purpose, location, or any other relevant criteria.
* Links - Objects that point to the actual shared folders hosted on different servers, providing the bridge between the logical DFS Namespace and the physical shared folders. Each link is associated with a specific target path that represents the location of the shared folder.

## DFS Namespace Key Concepts

* Replication - Replication in DFS Namespace ensures availability and redundancy by making folders and their contents accessible on multiple servers. This enhances fault tolerance and data protection. Replication settings can be configured for individual folders.
* Referrals - When a user accesses a DFS Namespace path, the DFS service provides referrals that giuide the user to the appropriate server hosting the shared folder. Referrals are based on criteria such as availability, proximity, and target selection settings.
* Standalone and Domain-Based Namespaces - DFS Namespace can be deployed in standalone or domain-based mode. Standalone mode is suited for small-scale deployments, while domain-based mode uses Active Directory to improve features, scalability, and management capabilities.

## DFS Replication

DFS Replication is a data synchronization technology that allows users to replicate files between multiple servers hosting DFS folders. It ensures that files are kept up-to-date across the replication group, providing redundancy, fault tolerance, and improved data availability.

## DFS Replication Key Components

* Replication Group - A logical collection of servers that participate in the replication process. It consists of one or more replicated folders and the associated member servers.
* Replicated Folders - The folders that you choose to replicate across the member servers. These folders can be located within a DFS Namespace or on local server paths.
* Member Servers - The servers that host the replicated folders and participate in the replication process. Each member server maintains a synchronized copy of the replicated folders.
* Replication Topology - Defines the flow of replication traffic within a replication group. It determines how files are replicated between member servers. Topology options include full mesh, hub and spoke, and custom topologies.

## DFS Replication Key Concepts

* Replication Schedule - Users can configure a replication schedule to specify when and how often replication occurs. It can be set to run continuously or at specific intervals.
* Conflict and Collision Handling - In case conflict or collisions occur when multiple servers modify the same file simultaneously, DFS Replication provides conflict resolution mechanisms to determine which version of the file should be preserved.
* Bandwidth Throttling - DFS Replication allows users to control the amount of network bandwidth used for replication. Users can configure throttling settings to ensure replication activities do not consume excessive network resources.
* Diagnostic and Monitoring Tools - Microsoft Windows provides various diagnostic and monitoring tools, such as DFS Management console, DFS Replication health reports, and event logs, to monitor the health and performance of DFS Replication.

## Benefits of DFS

* Unified Access: Simplify file access with a single logical namespace, enabling users to seamlessly retrieve files and folders from various servers.
* Enhanced Performance: Distribute workloads across multiple servers, preventing bottlenecks and improving overall system performance.
* Data Redundancy: Maintain synchronized file copies across servers using DFS Replication, ensuring data availability and protection against server failures.
* Scalability: Easily accommodate network changes by adding or removing servers and folders without disrupting user access.
* Efficient Resource Utilization: Optimize resource allocation through load balancing, resulting in efficient server usage and improved responsiveness.
* Centralized Management: Manage shared folders centrally using DFS Namespace, simplifying maintenance and enhancing file structure organization.

## Consider the Real World Scenario

* What are some of the key concepts associated with the use of DFS at HIM Corp?
* In what ways do you feel DFS Replication will benefit HIM Corp's efficiency?

## Knowledge Check

DFS helps simplify management and access of shared folders in Windows.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* DFS allows companies to organize and manage multiple shared folders across a network.
* DFS Namespace offers a user-friendly unified view of multiple file shares that might be located on different servers and presents them as a single directory tree.
* DFS Replication ensures that files in DFS Namespace folders are kept current across all servers.