# Introduction to Servers

Microsoft Windows Servers were created and first released for use in July 1993. Each specific server version is created to be paired with a specific client version. This helps to ensure that both the client and the server are compatible and have the same security base code.

## History & Windows Server Versions

Windows Server offers services to hosts and clients through roles and policies.

* Windows NT 3.1
* Windows NT 3.5
* Windows NT 3.51
* Windows NT 4.0
* Windows 2000
* Windows Server 2003
* Windows Server 2003 R2
* Windows Server 2008
* Windows Server 2008 R2
* Windows Server 2012
* Windows Server 2012 R2
* Windows Server 2016
* Windows Server 2019
* Windows Server 2022

## 2016 Version Improvements

* "Headless" Nano Server: It boasts a 92% smaller footprint.
* ReFS High-Performance File System: Enhances file system performance.
* AD FS v4 with OpenlD Token ID Support: Improves authentication capabilities.
* Hyper-V Hot-Add Virtual Hardware: Enables seamless hardware additions.
* VM Shielding and VM Multi-Tenancy: Enhances security and multi-tenancy support.
* PowerShell Direct for Programming Guest VMs: Facilitates guest VM management.

## 2019 Version New Features

 Container services:
* Support for Kubernetes (stable; v1.14)
* Support for Tigera Calico (an open-source networking and security solution for containers, virtual machines, and native host-based workloads)[
* Linux containers on Windows

Storage:
* Storage Spaces Direct
* Storage Migration Service
* Storage Replica
* System Insights

Security:
* Shielded Virtual Machines
* Improved Windows Defender Advanced Threat Protection (ATP)

Administration:
* Windows Admin Center
* SetupDiag (a diagnostic tool that can be used to obtain details about why an upgrade was unsuccessful
* OpenSSH included

## 2022 Version New Features

Security
* Enhanced boot-time security via TPM 2.0 and System Guard (a component of Microsoft Defender Antivirus)
* Credential Guard
* Hypervisor-protected Code Integrity (HVCI)
* UEFI Secure Boot
* Protection against malicious attacks via the DMA path
* DNS over HTTPS
* AES-256 encryption of SMB traffic
* SMB over QUIC instead of TCP

Storage
* Storage Migration Service (SMS)
* Compression of SMB traffic

Cloud
* Azure hybrid capabilities

## Client vs Server

The key distinction is that a client is used by end users to request and work with data, while a server receives thes,e requests and stores/manage data. Various server types will be covered in upcoming lessons.

![Client vs Server](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Client%20vs%20Server.png)

## Client to Server: "Can We Talk?"

The client OS makes requests of the server or requests 'services' from the server. The request type depends on the server type. For example:
1. DHCP Server Request: A DHCP server assigns IP addresses to clients upon request.
2. Web Server Request: Web servers store web pages, and clients connect to them to access websites.

## Client and Server Model

In a client-server model, computers play two roles: client and server. Take browsing the internet as an example. The computer running the browser is the client, requesting web pages from a web server. The server responds by sending the requested webpage. Clients request services/resources, while servers monitor and fulfill these requests or pass them to other servers.

![Client and Server Model](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Client%20and%20Server%20Model.png)

## Common Server

Common servers often serve multiple functions, and networks typically require several server types for efficient operation.
* Authentication Server - Checks if the client's login details are correct and allows network access if they're right. An authentication server is one of the first servers within a network contacted by the client requesting access.
* Database Server - Holds organized information that the client can ask for.
* File Server - Safely stores files and provides them to the client when needed.
* Web Server - Displays websites to the client when they click on links or type in addresses.
* Email Server - Sends, receives, and saves emails for the client to read.
* DHCP Server - Assigns IP addresses and other network information to client systems that request it.
* DNS Server - Helps the client's devices find websites by converting names into numbers.

## How Many Servers Are Needed?

* Efficiency Counts - While it's best to use separate servers for different services, one server can host multiple services. For example, a server can handle both DHCP and DNS.
* Major Downtime - One major disadvantage of hosting multiple services on a single server is if that one server fails for any reason, both services would be down.

## Web Servers

When you click a link on a website, your computer (client) requests information from the server where the website is stored. This server, known as a web server, responds with the website's data, including text and pictures. Computer and web servers communicate using a common language called Hypertext Transfer Protocol (HTTP). Web servers manage user access to hosted files, ensuring content delivery. Prominent web servers include Microsoft's 11S, Apache, and Nginx.

## Mail Servers

When you send an email, it goes to a mail server, which processes and delivers it. Mail servers manage email traffic over networks, like the internet. Mail servers receive emails from client computers and deliver them to other mail servers. They can also deliver emails to client computers, such as the one where you read your emails.

![Mail Servers](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Mail%20Servers.png)

## To Server or Not to Server? That Is the Question

Now that you know servers store, send, and receive data from clients, the real question is, do you need them or could you use a client instead? Theoretically, any system can act as a server, but it requires more resources to store the vast volumes of data than a client normally holds. These resources include RAM, CPU, disk drives, and storage.

## Client OS vs Server OS

Unlike a server OS, a typical client OS isn't equipped for heavy resource handling. While a client OS is built to serve a single user at a time, a server is designed to serve multiple users simultaneously. Due to this fact and the fact that a server OS is built to be more stable, more secure, more efficient, and has greater processing power for jobs, the necessity for at least one server is highly probable for networks beyond a very small scale.

## Server Purposes

Servers serve multiple purposes and come in different types. Selection depends on individual or organizational needs.

Server Uses
* Managing a network
* Sharing files or programs
* Hosting databases
* Hosting web pages
* Email

Types of Servers
* Web server
* Database server
* Email server
* Web proxy server
* DNS server
* FTP server 
* File server
* DHCP server
* Cloud server
* Application server
* Print server
* NTP server
* Radius server
* Syslog server

## Domain vs Workgroup

After understanding the basics of servers and their role in network management, let's see how servers, such as domain controllers, manage user accounts, authentication, and resources in a network domain.

Domain
* Central management: One or more servers manage and control all computers and users.
* Users are stored in a central database and can log on from any computer in the domain.

Workgroup
* Default settings for Windows.
* Computers are self-managed.
* Users are stored in a local database in each computer.

## Domain Concepts

Domain controllers (DCs) control access to resources in a domain. Servers that are domain members have resource access managed by a DC. Client authentication is managed by the DC.

![Domain Concepts](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Domain%20Concepts.png)

## Active Directory & Domains

The first domain created in an Active Directory (AD) forest is called the forest root domain. Trust between domains enables sharing of users and resources. In a single forest, all domains share a common schema and global catalog.

![Active Directory & Domains](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Active%20Directory%20%26%20Domains.png)

## Active Directory and Domain Versions

* Active Directory Domain Services (AD DS)
* Domain Name System (DNS)
* Dynamic Host Configuration Protocol (DHCP)
* Group Policy Management Console (GPMC)
* File Server (FS)

## Consider the Real World Scenario

* What kind of server(s) do you believe will be needed at HIM Corp?
* Will the HIM Corp. network require every type of server?

## Knowledge Check

A server provides data to users who request it.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

A server can be used to ( select all that apply)

A. Authenticate users.

B. Hand out IP addresses.

C. Host video games.

D. Host a website.

<details><summary>Answer</summary>
  <pre>
  A, B, C and D
  </pre>
</details>

## Summary

* Microsoft Windows Server has been around for several decades.
* New versions of the server OS are released every three years or so. Servers are the systems that store all of the data users need to complete their tasks.
* There are many different server types that can be used in a network.
* A client OS is designed to be used by one end user at a time, while a server is designed to handle multiple requests and be used by many end users at a time.
* Both Windows client and server OS are normally required and are used for all situations other than very small networks.

# Server Installation

## Let's Install

Before choosing a server version, consider its main role. Uniform OSs across servers aid troubleshooting and organization-wide consistency. New installation? Click "Install now." Repairing a corrupted installation? Choose "Repair your computer." 

![Let's Install](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Let's%20Install.png)

Next, the version of Windows Server 2016 to be installed is selected. For a version with a graphical user interface (GUI), choose Windows Server 2016 Standard Evaluation (Desktop Experience). The first option, often referred to as Core, is a command-line interface (CLI) version. It lacks a GUI but supports the same server roles as the Desktop Experience version. All operations in this version are performed through command lines.

![Let's Install 2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Let's%20Install%202.png)

The next screen shows the License Terms or EULA (end user license agreement). It is a best practice to read through the terms at least once.

![Let's Install 3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Let's%20Install%203.png)

The next step consists of two choices: Either upgrade the OS or perform a custom install. Since we are installing for the first time, we will choose: Custom: Install Windows Only (advanced).

![Let's Install 4](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Let's%20Install%204.png)

We'll choose the preselected default Drive. Once selected, click the Next button.

![Let's Install 5](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Let's%20Install%205.png)

Finally, the installation will begin, which may take several minutes to complete. Once the installation is complete, a Settings screen will appear. Here, you will enter a strong, secure password for your Administrator account.

![Let's Install 6](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Let's%20Install%206.png)

## Consider the Real World Scenario

* How secure is the password we chose for our HIM Corp. domain Administrator account?
* What would you do differently?

## Knowledge Check

Which password is the most secure?

A. Password 123

B. B1gDog

C. T00m4nypw2r3m3mbr!

D. Abc123!

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

## Summary

* During installation, ensure you choose the best OS version for the environment.
* The Upgrade option is only for pre-existing OS versions. A brand new install will require the Custom: Install Windows Only option.
* Choose a secure password for the Administrator account. This account type is the most likely to be targeted by attackers.

# Server Configuration

## Creating a Network Domain

After server installation, the server needs to be prepared to create a network domain and then add all other systems to that domain. Creating a Network Domain:
* Install the Active Directory Domain Services (AD DS) server role.
* Promote the server to a Domain Controller (DC).

Note: Not every server gets the AD DS role installed. Some servers are simply domain joined and will have other roles installed to service clients on the network. Every role or feature within a Windows Server can be found in the Server Manager tool.

![Creating a Network Domain](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Server%20Manager.png)

## The Need for a Directory

Active Directory Domain Services (AD DS) is the internal database that provides all users, computers, and other systems on the Domain with the following:
* Authentication.
* Directory services.
* Security policies.
* Other services within the Windows Domain.

Next, identify the steps to install AD DS.

## Prerequisites for Configuring Active Directory

Start by pulling up the Server Manager. Before implementing configurations for Active Directory, set a static IP address for the server and change the name of the server. Do this before creating a domain controller and a domain to avoid potential issues that may arise when a name change occurs after a domain has been created.

## Starting the Process

In the Server Manager window, select the Local Server option from the menu on the left-hand side. Then click on the blue link next to Ethernet that reads IPv4 address assigned by DHCP, IPv6 enabled.

![Starting the Process](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Starting%20the%20Process.png)

## Ethernet Properties

On the next screen, right click on Ethernet and choose Properties.

![Ethernet Properties](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Ethernet%20Properties.png)

Next, select the Internet Protocol Version 4 (TCP/I Pv4) and click on the Properties button.

![Ethernet Properties 2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Ethernet%20Propoerties%202.png)

## Properties Within Properties

In the TCP/IPv4 Properties for Internet Protocol Version 4, select Use the following IP address. Then enter the IP address and subnet mask for Server1 as well as the Preferred DNS server. For this network, the preferred DNS server will be Server1, so enter the same IP address, then click OK.

![Properties Within Properties](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Properties%20Within%20Properties.png)

## Change the Server Name

Next, change the server name. In Server Manager, click on the blue link to the right of the text Computer Name.

![Change the Server Name](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Change%20the%20Server%20Name.png)

## Computer Name & Domain Changes

In the System Properties window, click on the Change button. Change the name to Server1 and click OK.

![Computer Name & Domain Changes](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Computer%20Name%20%26%20Domain%20Changes.png)

## Apply the Changes

A pop-up window will appear that reads: "You must restart your computer to apply these changes." Click the button that says OK at the bottom of the pop-up.

![Apply the Changes](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Apply%20the%20Changes.png)

Then, click Restart Now.

![Apply the Changes 2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Apply%20the%20Changes%202.png)

## Adding Roles and Features

Once the system is running, go back to Server Manager, where you have multiple options for each task. To add roles and features, consider these two choices:
1. Click Add Roles and Features (blue text).
2. Click Manage at the top right and select Add Roles and Features from the dropdown.

Both of these options will navigate you to the same place.

![Adding Roles and Features](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Adding%20Roles%20and%20Features.png)

### Before You Begin

The first screen of the Add Roles and Features Wizard contains Before You Begin information. It is best practice to read through this before clicking on the Next button.

![Before You Begin](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Add%20Roles%20and%20Features%20-%20Before%20Your%20Begin.png)

### Installation Type

Next, choose the Installation Type. Select Role-based or feature-based installation. Ensure the radio button is selected by verifying that the black dot is inside it. Then, click Next.

![Installation Type](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Add%20Roles%20and%20Features%20-%20Installation%20Type.png)

### Server Selection

On the Select destination server page, click the radio button next to the Select a server from the server pool option. Make sure Server1 is highlighted blue in the Server Pool box. Then, click Next.

![Server Selection](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Add%20Roles%20and%20Features%20-%20Server%20Selection.png)

### Server Roles

On the Select server roles page, check the Active Directory Domain Services box.

![Server Roles](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Add%20Roles%20and%20Features%20-%20Server%20Roles.png)

### Adding Features

A pop-up box will appear displaying the features that will be added with the selection. Click on Add Features at the bottom.

![Adding Features](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Add%20Roles%20and%20Features%20-%20Adding%20Features.png)

Click Next at the bottom of the Select server roles page.

![Adding Features 2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Add%20Roles%20and%20Features%20-%20Adding%20Features%202.png)

### Features

On the next page, do not choose anything on the screen. Leave it as is and click Next.

![Features](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Add%20Roles%20and%20Features%20-%20Features.png)

### Active Directory Domain Services (AD DS)

On the next page, Active Directory Domain Services, click Next.

![Active Directory Domain Services (AD DS)](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Add%20Roles%20and%20Features%20%20-%20AD%20DS.png)

### Confirmation

On the Confirmation page, check the box next to the text that reads: "Restart the destination server automatically if required' and click Yes on the pop-up window.

![Confirmation](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Add%20Roles%20and%20Features%20-%20Confirmation.png)

### Install

Then click Install at the bottom of the Confirmation page.

![Install](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Add%20Roles%20and%20Features%20-%20Install.png)

Once the installation is successfully completed, click the Close button.

![Install 2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Add%20Roles%20and%20Features%20-%20Install%202.png)

## Consider the Real World Scenario

* Why do we want to install ADDS on HIM Corp. servers?
* How does Server Manager help with the installation of Roles and Features on servers?

## Promoting to a Domain Controller (DC)

On the dashboard in Server Manager, select the notification flag on the top right-hand side and click Promote this server to a domain 
controller.

![Promoting to a Domain Controller (DC)](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Promoting%20to%20a%20Domain%20Controller.png)

### Deployment Configuration

As this is the first domain controller in the network, select Add a new forest. For the root domain name, enter cyber.local and then click the Next button at the bottom of the Wizard.

![Deployment Configuration](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Domain%20Controller%20-%20Deployment%20Configuration.png)

### DC Options

Promoting a Windows member server to a Domain Controller requires a DSRM admin password. This password is for the Administrator account used during DSRM mode, typically when Active Directory experiences issues, such as during system state backups. Enter the lab password, Pa$$w0rd, and click Next.

![DC Options](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Domain%20Controller%20-%20DC%20Options.png)

### DNS Options

On the DNS options page, a warning about DNS delegation not being created may appear. This is because the server can't create a delegation to a public DNS zone above the current domain, but it's safe to ignore as it's unnecessary for the local Active Directory domain. Click Next.

![DNS Options](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Domain%20Controller%20-%20DNS%20Options.png)

### Additional Options

The next screen will auto-fill the NetBIOS domain name. The NetBIOS name is a shorter way of identifying the systems on the domain in lieu of calling them by their fully qualified domain name (FQDN), such as Server1.cyber.local. Click Next after verifying that the NetBIOS domain name has populated.

![Additional Options](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Domain%20Controller%20-%20Additional%20Options.png)

### Paths

The Paths page displays default locations for:
* Database folder (for Active Directory database).
* Log files folder (for AD logs).
* SYSVOL folder (for group policy, security info, login scripts, etc.).

These paths can be modified to point to a log storage server if one has been set up. However, we will keep these as the default configurations. Click Next.

![Paths](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Domain%20Controller%20-%20Paths.png)

### Review options

The next screen shows a summary of the selected options. The View Script button allows you to view a PowerShell script that can be used if other servers need to be promoted to domain controller. Review the selections and click Next.

![Review Options](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Domain%20Controller%20-%20Review%20Options.png)

### Prerequisite Check

Click Install once all the prerequisites have passed. Once the installation is complete, the server will reboot.

![Prerequisite Check](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Domain%20Controller%20-%20Prerequisites%20Check.png)

### After the Installation

When logging back into the server, the domain name should now appear before the username. This lets us know that the server is now a part of the newly created domain.

![After the Installation](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Domain%20Controller%20-%20After%20the%20Installation.png)

## Verify the Domain Creation

In Server Manager, verify the domain creation by clicking on Local Server on the left-hand side of the menu. The domain should now be listed as cyber.local instead of Workgroup.

![Verify the Domain Creation](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week1/Verifying%20the%20Domain%20Creation.png)

## Knowledge Check

A domain can't be created without a forest.

<details><summary>Answer</summary>
  <pre>
  False
  </pre>
</details>

## Summary

* Microsoft Windows Server 2016 installation is very similar to Windows 10 Client installation.
* AD OS enables the management of all objects within a domain, such as computers, printers, etc.
* Promoting a server to a DC provides network administrators with a central location to ensure the security of the domain and all of the systems within the domain.