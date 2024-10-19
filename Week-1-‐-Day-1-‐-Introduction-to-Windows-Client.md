# Windows Environment

## Client vs Server

Computers that are usually used by consumers at home are most often installed with a client operating system. Users use these client systems to check and write emails, surf the internet, play games, or, in a corporate environment, perform their job duties. A server receives requests from a client, and stores/manages data. There are many types of servers. This will be covered in a future module.

## History of Windows

There have been many versions of Microsoft Windows client throughout the years. The first version was Windows 1.01, which was released in 1985 and was the first attempt by Microsoft at a graphical user interface (GUI). It looked nothing like the Windows we know today!

* Windows 1.0
* Windows 2.0
* Windows 2.1
* Windows 3.0
* Windows 3.1
* Windows 95
* Windows 98
* Windows Me
* Windows NT 3.1
* Windows NT 3.5
* Windows NT 3.51
* Windows NT 4.0
* Windows 2000
* Windows XP
* Windows Vista
* Windows 7
* Windows 8
* Windows 8.1
* Windows 10
* Windows 11

## Which Version IS Used Today?

Windows 10 is the most popular version, with Windows 11 as the latest. Each new version aims to enhance security, adapting to evolving cybersecurity challenges in the past 35+ years.

## Out With the Old, in With the New?

Upgrading to a new Windows version can be costly and time-consuming, especially for businesses with software tailored to older OSs. Legacy devices, outdated and incompatible with modern systems, might still be in use due to these factors. However, using an unsupported OS can pose significant cybersecurity risks.

## Desktop Windows Version Market Share Worldwide - March 2024

* Windows 7 - 3%
* Windows 10 - 69%
* Windows 11 - 26%

## Consider the Real World Scenario

* Why would HIM Corp. want to use Windows 10 instead of the Windows 11 version of the client OS?
* Why is it important to upgrade from Windows 7?

## Install Windows

Installing Windows is straightforward.
* Step 1: Download the ISO file. An ISO file (also known as an ISO image) is an optical disk image that is an exact copy of an entire disk, such as a CD or DVD. In this case, the ISO file contains the entire image of a CD that would have been used to install Windows 10 onto a computer hard drive.
* Step 2: When you download the ISO file, you will normally find it inside your Downloads folder on your computer. It is best to create a new folder on your computer labeled ISO and cut/paste the ISO file to the new folder.
* Step 3: Start the installation process by selecting the Windows version (the home edition does not have the necessary networking and sharing required to use in a corporate environment). Follow the installation procedure guide to set up the amount of CPU, RAM, and hard disk space needed for your installation. The installation can take a long while and there is not much you will need to do while the OS is installing.
* Step 4: Once the installation is complete, the system will walk you through creating your first user and login, setting the time, and other extra steps that you may or may not need to do.

## Knowledge Check

A client OS is normally used by an ______ to complete tasks for their job.

<details><summary>Answer</summary>
  <pre>
  end user
  </pre>
</details>

## Summary

* Microsoft Windows has been around for over 35+ years and has a large market share of the OS in use today.
* Each version of Windows OS is more secure than its predecessors due to the ever-growing cybersecurity risks in the world today.
* There are two kinds of Windows OS: client and server. The client is used for computers that end users will work on, while the server is where everything the client needs is stored.
* Installation of Windows is a relatively user-friendly task with guided screens to help the installer set up the system as needed.

# Client Configuration

## The Bones and the Muscles of Windows Client

Configuring Windows client depends on your company's security requirements. There are some default folders and applications within those folders that should not be accessible to all end users. Some default folders and applications, like Control Panel, might be restricted from end user access to prevent system changes.

## Control Panel Common Settings

Windows OS offers various Control Panel settings, with some being more frequently used than others. These include:
* Windows Firewall
* System
* Administrative Tools
* Network

## Security Risks?

Though not immediately obvious as security risks, users who lack proper education may inadvertently create system vulnerabilities. The Control Panel provides access to applications that can alter Windows client behavior, and we will cover some of these.

## Windows Firewall

Windows Firewall controls access to the Windows client for users, apps, websites, and systems. It's a crucial part of system security, with a consistent interface in both OS versions, allowing for enabling/disabling and advanced rule management.

![Windows Firewall](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Windows%20Firewall.png)

## Windows System

Windows System allows users access to system information and configuration settings, which may vary in format between versions. It offers a technical overview and the capability to join a domain environment.

![Windows System](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Windows%20System.png)

## Windows Administrative Tools

Administrative Tools contain applications for administrators and advanced users, with a consistent format across OS versions. These tools handle administrative tasks like computer and service management.

![Windows Administrative Tools](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Windows%20Administrative%20Tools.png)

## Windows Device Manager

Device Manager has a consistent format across OS versions and can be found in Computer Management. It offers a view of connected hardware components.

![Windows Device Manager](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Windows%20Device%20Manager.png)

## Windows Event Viewer

Event Viewer has a consistent format across OS versions. It is an administrative tool that displays logs and system messages regarding events that occur in the system.

![Windows Event Viewer](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Windows%20Event%20Viewer.png)

## Windows Network Center

The format of Windows Network Center varies among OS versions, but allows for network interface card (NIC) configurations, including IP address assignment.

![Windows Network Center](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Windows%20Network%20Center.png)

## Consider the Real World Scenario

* In your initial setup for your client, what programs or folders would you block the end user from viewing or accessing?
* What programs or folders do you think would be relevant for the end user to have access to and why? How would you explain to your client the rationale behind the selection of programs and folders for end user access?

## The Body of Windows Client

You have discussed some of the internal parts that make up the whole of Windows OS. These internal parts are important for the OS and its installed applications so that they can continue to function normally. However, they are susceptible to manipulation by attackers and unknowledgeable end users. When selecting programs and folders that end users can access on the Windows client OS, it's important to prioritize their job needs while ensuring security, efficiency, and effectiveness.

## Consider the Real World Scenario

* What questions would you ask the company about end users, departments, offices, and their daily job requirements?
* How would you document your initial setup?

## Knowledge Check

The ______ is where you would find applications that can be used to change settings and configurations within the Windows client.

<details><summary>Answer</summary>
  <pre>
  Control Panel
  </pre>
</details>

## Summary

* Windows client has many applications that can be used to add, remove, and modify settings and programs. The majority of these applications are found inside the Control Panel.
* Windows Firewall defends Windows clients by regulating access for users, apps, websites, and systems.
* Windows System allows users access system information and configuration settings.
* Windows Administrative tools handle administrative tasks like computer and service management.
* Device Manager offers a view of connected hardware components. Event Viewer displays a running log of application and system messages, including errors, information, and warnings.
* Network Center allows for network interface card (NIC) configurations, including IP address assignment.

# Introduction to the CMD

## Let's Talk to the System!

Command prompt (or CMD as it is known) is a direct way to interact with the Windows OS. Within CMD, we can run commands that enable further troubleshooting, as well as the creation and modification of folders, files, and even users. In cybersecurity, CMD is frequently used for verifying settings, executing batch scripts, and automating system/network checks.

## Working within CMD

CMD allows for quick and efficient folder and file creation, bypassing the GUI. Some of the commands that you can use are:
* cd - Changes the directory.
* dir - Lists the directories and shows details about the directories, such as date of creation or modification and what size it is in bytes.
* copy - Used in CMD to copy files to a different directory.
* move - Relocates files to a different directory.
* mkdir - Creates a new directory.
* rmdir - Deletes or removes a directory that is no longer needed.
* whoami - Displays the current user's username.
* net local group IT-Managers /comment:"System Administrator" - Adds a comment to the "IT-Managers" local group.
* echo "Not so hidden" > secrets.txt - Creates a file named "secrets.txt" with the content "Not so hidden."
* attrib +H secrets.txt - Hides the "secrets.txt" file using the hidden attribute.
* dir -h - Lists files and directories, including hidden ones if supported.

## File System Navigation

Navigation in CMD is done using cd. The destination can be defined as an absolute path. Navigation can also be done according to the relative location.

![File System Navigation](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/File%20System%20Navigation.png)

## File & Directory Lists

Listing directories is done using dir. dir also provides data, such as the date the file was uploaded and the size of the file.

![File & Directory Lists](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/File%20%26%20Directory%20Lists.png)

## CMD Help

Help information can be displayed for CMD commands. The /? flag can be used to display a description of the command.

![CMD Help](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/CMD%20Help.png)

## Consider the Real World Scenario

* While installing a new system for your client, when do you think you would need to quickly verify directories or folders without having to search through the GUI?

## Cyberskills

### CMD Commands in Action

* Step 1: Open a CMD prompt
* Step 2: Navigate to the Documents directory.
* Step 3: Create a new directory named test.
* Step 4: List the contents of Documents to verify that the test was created.
* Step 5: Navigate to test and create another directory named me.
* Step 6: Move me to C:\

### Research Some Additional Commands

1. Using a browser search engine of your choice, search for Windows CMD commands that a cybersecurity expert might use in their daily tasks.
2. Practice one or two of these commands on your own.
3. Be prepared to discuss the command(s) that you chose and explain what the command does and why it is used in the cybersecurity field.

Now that you have completed your research, provide at least one example of a command that you have found and tested. Explain why you feel this command would be useful to a cybersecurity analyst. Some examples of new commands:
* Nslookup 
* Ping 
* Tracert 
* arp -a 
* ipconf ig / all 
* Netstat 
* path ( just to name a few)

## Knowledge Check

We can use CMD to create or remove files and directories within the Windows environment.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

Which command is used to list the files in a directory using CMD?

A. files

B. dir

C. show files

D. ls

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

## Summary

* Using CMD, we are able troubleshoot network connections, maintain system security, and create users and groups all from one application.
* There are several commands used within the cybersecurity field that enable an analyst to perform their daily duties to keep networks and systems safe.
* Familiarity with the most common commands is beneficial for a rewarding career in cybersecurity.

# Users and Groups

* Users - Windows provides several types of users to enable a variety of privilege sets.
* Groups - Groups are used in Windows to apply collective permission sets to members.

## Users and Groups Management

Users and groups, working together for the common (secure) good. Understanding secure user and group creation is crucial to protect systems and networks from daily vulnerabilities, both internal and external. One of the main security points to remember is:

A user account should be created for each individual. A group account should be created for each unique group or team within your company that requires specific rights or permissions to access assets across the network.

## Users and Groups Best Practices

This approach allows easy removal or transfer of user accounts between groups, avoiding manual permission checks. It prevents retaining outdated or missing new permissions.
* Create group accounts with necessary permissions, e.g., Payroll for payroll access.
* Assign user accounts to appropriate group accounts.
* Avoid granting permissions directly to user accounts.
* Always assign permissions to group accounts and place users in the correct group.

## Windows Users

* Guest User
* Standard User
* Administrator
* NT Authority

## Common Windows Groups

* Administrators - Users in this group have complete access to the computer.
* Users - Users in this group have restricted access to prevent intentional or accidental damage.
* Guests - This is similar to the users group, but all data is deleted upon logout.

## Looking at Group Accounts

Group accounts are collections of multiple user accounts that have a need to share the same resources on the network, such as files, folders, applications, printers, etc. Group accounts simplify resource sharing among multiple users, allowing administrators to efficiently grant necessary permissions within a group. Users within these groups must have consistent security clearance for accessing group resources. Assigning security rights to groups and placing users within them is a more effective approach to maintain network security and user access.

## Managing Local Users and Groups

User and group settings are in the Computer Management tool. This feature displays all local users and groups in the system. It also enables creation and deletion of users and groups.

![Managing Local Users and Groups](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Managing%20Local%20Users%20and%20Groups.png)

## Local Users and Groups

Each Windows OS computer has 'local users and groups' installed by default, exclusively for that machine."Local" means it's for that machine only, not for network use. Local users and groups can be created via GUI or CMD. Both options work the same way and produce the same outcome in the end. The GUI allows users and groups management with a mouse and keyboard. Alternatively, CMD allows command-line creation without opening the interface. Both options yield the same results.

## CMD Users & Groups

Users and groups can also be created via the CMD. The net.exe utility processes user and group commands, such as:
```
net user
```
```
net localgroup
```

![CMD Users & Groups](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/CMD%20Users%20%26%20Groups.png)

## Switching Users

When a user is logged into the Windows system, a different user defined on the computer can replace the connected user using the Switch user option. The option is accessed via the Start menu.

![Switching Users](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Switching%20Users.png)

## Consider the Real World Scenario

* Which group would you put the majority of the HIM Corp. user accounts into once you have created them?
* Why would you limit the user accounts that you put into the Administrators group at HIM Corp?

## Knowledge Check

It is generally better to assign permissions and rights to groups and then add users to the groups. This is because it is easier to manage permissions and rights at the group level than at the user level.

<details><summary>Answer</summary>
  <pre>
  False
  </pre>
</details>

## Summary

* On the local machine, user and group accounts can be created to securely provide access to the OS and resources.
* Group accounts should be created for each group that needs access. Each group should be assigned with the appropriate security permissions and rights.
* User accounts should be placed into the group account once the permissions and rights have been assigned to the group account.

# Windows Client Security

## How Do We Keep the Client Secure?

The client computer is the end user's workspace, but also a prime target for phishing attacks and potential network breaches. Users pose security risks due to their unpredictable actions. Administrators must maximize client system security by preventing vulnerabilities. Two common methods are:
1. Employing Windows Update to apply timely patches and security fixes.
2. Ensuring regular backups to facilitate recovery in cases like ransomware attacks.

## CIA Triad and Client Security

The CIA triad is a cybersecurity model that simplifies understanding cybersecurity by focusing on three main aspects:
* Confidentiality - Protecting sensitive information from unauthorized access.
* Integrity - Ensuring data accuracy and trustworthiness, detecting unauthorized changes.
* Availability - Ensuring data is accessible when needed, typically through operational servers.

![CIA Triad and Client Security](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Application%20to%20Ensure%20CIA%20is%20in%20Place.png)

## Defend Our Windows!

Windows Defender has been around for a long time within the Windows family of operating systems. Over time, it has become stronger and more versatile at protecting the Windows OS. Formerly known as Windows Defender, now called Windows Security, it provides robust protection for Windows OS, including defense against viruses, firewall, network and application security, and local device protection. More details will be covered in future lessons.

## Windows Defender

* Windows 7 - The purpose of Defender was to detect and remove spyware from the system.
* Windows 10 - Defender was upgraded for Windows 10 and is now called Windows Security. It features real-time protection.

## Windows Defender Features

* Exploit Guard - Protection against various attacks.
* Application Guard - Protection against exploits within browsers.
* Advanced Threat Protection - Detection of threats based on behavior.
* Real-Time Protection - Scans for threats and viruses in real time.
* Cloud-Delivered Protection - Updates protection via Windows cloud data.

## Windows Updates

A best practice is to periodically verify that the Windows OS is up-to-date. Microsoft delivers updates whenever necessary. Updates may be issued to fix bugs or improve security features.

![Windows Updates](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Windows%20Updates.png)

## Windows Backup

All Windows users should back up the system periodically. Backup will ensure that system data is stored for later use if, for example, a system failure occurs or if data is damaged.

![Windows Backup](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Windows%20Backup.png)

## Security Features

Within Windows client, there are a few applications that can be used to ensure that CIA is in place.
* Bitlocker - Provides full-drive encryption and is available for Windows Pro, Enterprise and Education versions, in both Server and Client.
* User Account Control (UAC) - Limits application execution for users with basic privileges.

## Consider the Real World Scenario

* Which applications within Windows Security should be enabled on the client systems at HIM Corp?
* How could you prevent a ransomware attack from costing HIM Corp. financial loss?

## Knowledge Check

The most important things that should be done in Windows Client to keep the system secure are:

A. Run Windows Update monthly.

B. Unplug it from the internet nightly.

C. Create frequent backups.

D. Turn the system off.

<details><summary>Answer</summary>
  <pre>
  A & C
  </pre>
</details>

## Summary

* Keeping the client OS secure is at the top of the list in today's cybersecurity landscape.
* The CIA triad is a cybersecurity model that describes the three main goals of any cybersecurity system: Confidentiality, integrity, and availability. It is a useful framework for thinking about cybersecurity and can help organizations develop effective security measures.
* Using applications such as Bitlocker and UAC can prevent unauthorized users from accessing the system and confidential information on the system.
* There are a variety of features included in Windows Security, such as firewall and network protection and app and browser control. These features can help mitigate many vulnerabilities on the client.