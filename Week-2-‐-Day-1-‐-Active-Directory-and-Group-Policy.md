# Active Directory (AD) Fundamentals

Active Directory (AD) serves as the backbone of every domain and organization, centralizing tasks and enhancing security. AD enables administrators to manage the following key entities:
* Users
* Computers
* Groups
* Objects

AD permissions also control access to network resources via objects.

## Background & History

Initially, the network was a simple linear bus format (a workgroup). Before this, computers were entirely disconnected, requiring manual information sharing. In the late 1990s, Microsoft introduced AD, a hierarchical directory service ideal for large organizations. It centralized authentication and authorization for the domain.
* Local
* Workgroup
* Domain
* Active Directory

## Windows Authentication Concepts

In Windows Authentication:
* Identification: Defines who you are.
* Authentication: Proves your identity.
* Authorization: Determines your resource access.

These concepts govern Active Directory's access control, crucial for the principle of least privilege. Accounts have various access tiers (admin, user, guest, etc.).

## AD Breakdown

Active Directory manages network devices, centralizing:
* Users and their permissions.
* When and where users are allowed within the network.
* Usernames and passwords used on the network.

## Network Administration

AD allows network administrators to create and manage objects, users, and domains within a network. An administrator can create a group of users and give them specific access and privileges to certain directories on the server. As the network grows, AD allows multiple users to be organized into logical groups and subgroups while providing access control at each level.

## Active Directory Structure

Trees in a Forest

Active Directory organizes objects like users, groups, and computers into a hierarchical structure called a tree.
* A tree consists of domains that automatically trust each other, enabling seamless sharing of files, folders, and applications.
* A forest consists of multiple domains, potentially arranged in different trees, that share a common schema and configuration, with automatic trust relationships.

![Active Directory Structure](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Ctive%20Directory%20Structure.png)

## Domain Controllers

Domain Controllers (DC) in Active Directory (AD):
* Manage user authentication and access control.
* Store user data and verify logins.
* Ensure network security.

A domain controller is a key server in Active Directory (AD) that manages user authentication and access control within a Windows network. It stores user information, verifies logins, and ensures security across the network.

## Active Directory Domain Services

Active Directory Domain Services, or AD OS, is implemented on servers when they are promoted to domain controllers (DC). AD OS controls access to resources contained within domains or from trusted domains. The Active Directory Users and Computers (ADUC) is a tool available on domain controllers (DC) for managing elements within the domain. ADUC is a Microsoft Management Console (MMC) snap-in that allows for centralized management of AD objects such as users, computers, groups, organizational units (OUs), and their attributes.

## Active Directory Object Containers

Object containers are like folders that group and organize items such as users and computers. They streamline network administration by organizing and applying uniform policies to specific groups of items. Object Containers:
* Organize users, groups, and computers.
* Apply uniform policies.

![Active Directory Object Containers](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Active%20Directory%20Object%20Containers.png)

## AD Users & Computers (ADUC)

* ADUC = Active Directory Users & Computers
* OU = Organizational Unit
* ADUC is a tool for managing AD objects: Users, computers, groups, OUs, and attributes.
* OUs organize and apply policies to these objects.
* ADUC can be integrated with third-party interfaces.

## Sites & Services

* Sites represent physical network structures or topologies.
* Sites store network topology information, such as sites, subnets, and site link objects.
* Sites enable efficient replication of topologies.
* Sites are how a client finds a DC located closest to them.

## Domains & Trusts

* Trusts enable and control resource access between domains.
* User/group access configuration is necessary even after trust setup.
* In a single forest with multiple domains, trusts enable resource sharing.
* Trusts can also restrict access to certain domains and their resources.

## Trust Types

* Transitive Trust - When one domain trusts another, it extends automatically to shared domains, like parent-child domain trust. Example: If Domain A trusts Domain B, and Domain B trusts Domain C, then Domain A will trust Domain C and vice versa (because they both trust Domain B).
* Non-Transitive Trust - This trust type must be manually set up. The two domains will not share anything until the trust is set up. Example: A domain in one forest trusts a domain in a different forest.
* One-Way Trust - This trust only runs one way between domains. Example: Domain A trusts Domain B, but Domain B does not trust Domain A.
* Two-Way Trust - Both domains trust each other equally. Users from either domain can access resources from the other domain. Example: Domain A trusts Domain B, and Domain B trusts Domain A.

## Active Directory Trusts

* Transitive - If A trusts B, and B trusts C, then A trusts C.
* Two-Way - Complete trust between two forests.
* One-Way - Unidirectional authentication path.

## Certificate Services in AD

* On the internet, X.509 certificates allow secure internet communication and authentication (SSL/TLS, SFTP, SSH).
* In a domain, they add extra security to resources. They require configuration and lifecycle management.
* You can install Microsoft AD certificate services or hire external companies like Comodo or Verisign for X.509 certificates.

![Certificate Services in AD](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Certificate%20Services%20in%20AD.png)

## Consider the Real World Scenario

* Thinking about the industry HIM Corp. works in, what groups would you create to put users in?
* Define the OUs that might need to be created for HIM Corp's domain hierarchy.
* Should there be more than one domain at HIM Corp? Why or why not?

## Knowledge Check

Which type of trust allows all domains to trust each other?

A. Transitive Trust

B. Non-Transitive Trust

C. One-Way Trust

D. Two-Way Trust

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

## Summary

* AD was created in the late 1990s to enable domains to be organized and more secure.
* AD OS has roles and features to assign permissions to users/groups within a domain.
* Active Directory hierarchy is a forest with objects like users, computers, and printers arranged in a tree-like structure. Trees have domains that trust each other, allowing shared resources.
* When there is more than one domain in a forest, trusts are automatically established between the domains, allowing users from each domain to share resources.
* The Domain Controller is an important server in Active Directory that handles user authentication, access control, and directory data management.

# Active Directory (AD) Objects

## Active Directory User

When creating a user:
* Some fields are mandatory.
* Some fields are optional.
* Additional options can be set after the wizard is completed.

## New Object: User

Various formats can be used for user login.

![New Object: User](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/New%20Object%20User.png)

## Administering User Objects

Administration of the user object includes:
* Setting and resetting passwords.
* Changing names.
* Adding departments.
* Organizations.
* Phone numbers.
* Adding or removing users from a group.

## Profiles

* Profiles allow users to maintain their desktop and home folder configurations.
* Local profiles are tied to a specific device or computer.
* Roaming profiles can be applied to any device on a domain.

## Active Directory Groups

* Contain users and possibly other groups.
* Simplify assignment of access to resources.
* AD has different types of groups, which are covered next.

## Group Objects

* Domain Local - Within the domain only. - Users, global, and universal groups from any domain.
* Global - Any domain within the forest. - Users and global groups from the same domain.
* Universal - Any domain within the forest or trusting forests. - Users, global, and universal groups from any domain.

## Built-In Groups

When AD OS is installed initially, there are several built-in groups that are also installed. They can be used if needed, or new ones can be created.

![Built-In Groups](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Built-In%20Groups.png)

## Computer Objects

* Can represent Windows client or server systems.
* Are added automatically when a client computer joins a domain.
* Can also be added manually.

![Computer Objects](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Computer%20Objects.png)

## Consider the Real World Scenario

* How would you group user objects?
* Do you see the need for different group objects within the HIM Corp. domain?

## Knowledge Check

When creating a user object, inputting the user's last name is not mandatory.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* User objects are created within AD DS to authenticate and authorize users to access resources on a domain.
* User objects can be added to groups.
* Group objects are created for different teams, departments, offices, or general groups within a domain.
* Permissions are assigned to the group objects and not to individual users.
* Computer objects are added to a computer's OU when the computer is added to the domain ( or they can be added manually).
* Clients or servers can be a computer object.

# Group Policy Introduction

Group Policy is an efficient and effective security tool used in Active Directory. With a hierarchical infrastructure, it allows for the implementation of security configurations for the domain's users and computers. Typically, Group Policies are used to set up:
* Desktop management
* Security settings
* Remote application deployment
* Network configuration
* Services

## Policies vs Preferences

Policies
* Enforce registry keys and values.
* Users lack the ability to change specific settings.
* Can only be changed by authorized administrators.

Preferences
* Set defaults for applications and the user environment.
* Allow users to edit, remove, or change settings.
* Authorized administrators may change default; users can change specifics.

## GPO Administration

GPOs have predefined policies that are configured using client-side extensions (CSEs). These CSEs play a crucial role in administering GPOs by applying them to users or their devices. After creating a GPO, the server synchronizes it across the domain, ensuring that all users and devices within the domain receive and enforce the associated group policies.

## GPO Syncing Time

The default time for automatically syncing the GPOs is 90 minutes, but this time can be changed by the administrator or manually refreshed using the gpupdate /force command inside of a prompt.

![GPO Syncing Time](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/GPO%20Syncing%20Time.png)

## Components of a Group Policy

There are many components used in Group Policy. Some main components include:
* Group Policy Management Console (GPMC) - An admin tool for creating, viewing, and managing Group Policy Objects (GPOs) within the domain.
* Domain Controller - An Active Directory (AD) server that has been promoted to domain controller (DC) and that serves as the source of GPOs for client computers. Group Policy is configured in AD OS on the domain controller.
* Group Policy Client - The client computer where GPOs are applied.
* Group Policy Datastore - An AD datastore that stores created GPOs and serves as a file system repository for user and computer extension policy settings along with administrative template policy settings.
* Administrative Templates - Templates used to configure registry settings, security settings, script files (e.g., login/logoff scripts, startup/shutdown scripts), and software installation details within GPOs.

## User or Computer?

Policies can be created for either users or computers. A computer configuration GPO can be initiated when the computer starts or when it is shutdown. These policies are applied to the local computer and do not change when a different user logs in. An example of a startup or shutdown computer configuration policy could be a script that was created to clear the browser history when the computer is shut down.

![User or Computer?](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/User%20or%20Computer.png)

## User Configuration Policies

User Configuration Policies are linked to Organizational Units (OUs) and apply to users within those OUs upon logging into any computer in the domain. These policies can vary based on the user's group memberships within the OU. For example, a user configuration policy might automatically map a network drive accessible to the user upon login.

## Consider the Real World Scenario

* Given the sensitive health insurance data that HIM Corp. deals with, should user or computer configuration GPOs, or both, be put in place on the domain?
* Would you use a GPO to ensure that users could not copy data to an external USB drive? Why or why not?

## Knowledge Check

Which configurations can be set in Group Policy? (Choose two answers)

A. User

B. Download

C. Desktop

D. Computer

<details><summary>Answer</summary>
  <pre>
  A & D
  </pre>
</details>

## Summary

* Group Policy is an integral security tool used within Microsoft Windows domains that enables the management of user and computer configurations.
* Some important components of a GPO include GPMC, Group Policy Server, and Group Policy Client.
* A computer configuration policy is created to control what can happen when a computer is started or shut down.
* A user configuration policy is created to control what users can and cannot access.

# Group Policy Management

## GPOs and Domain Security

GPOs offer robust security configurations that safeguard user and computer settings against both internal and external domain threats. Administrators can apply GPOs to specific OUs or the entire domain, with the default domain policy linked at the domain level.

## Why Use GPOs?

* GPOs boost security by customizing password policies for complexity, history, and change interva.ls. They also enable the collection of detailed event logs for auditing and tracking login activities.
* GPOs automate software installations, including OS patches, saving admin time and ensuring systematic updates.
* Like many Windows components, GPOs follow a hierarchical tree structure.

![Why Use GPOs?](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Why%20Use%20GPOs.png)

## Local vs Domain GPOs

There are two types of Group Policies:
* Local Group Policy (Non-Domain; Local)
* Group Policy (Domain-Based; AD)

Every Windows computer has a local group policy that is just for that computer and the users that log onto that computer. While the settings might look exactly like the domain Group Policy settings, they are a fraction of what is contained in the domain GPMC.

## Local Policy vs Domain Policy

The key distinction lies in management. Local Group Policy is locally controlled and can only be changed on a specific computer, while Domain Group Policy is centrally managed via AD GPMC, offering broader control across the domain.

![Local Policy vs Domain Policy](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Local%20Policy%20vs%20Domain%20Policy.png)

A DC has one or more centralized group policies that affect all computers and users within the AD domain. Using these centralized GPOs, an administrator can link one or more GPOs to any specific user, computer, or OU.

![Local Policy vs Domain Policy 2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Local%20Policy%20vs%20Domain%20Policy%202.png)

## Group Policy Processing Order

In Group Policy, the processing order is critical. Misconfigurations can lead to policies being overwritten by subsequent GPOs. This order is dictated by link priority. GPOs processed last, with the lowest link number, hold the highest precedence, overriding earlier GPO policies. Computer configuration policies always take precedence over user configuration policies.

![Group Policy Processing Order](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Group%20Policy%20Processing%20Order.png)

## Visual of the GPO Processing Order

Look at the GPO processing order. In an OU, administrators can block inheritance to stop higher-level OU policies from affecting it, useful in the parent-child Group Policy hierarchy. If inheritance isn't blocked, parent OU policies apply to child OUs. Yet, a parent-level GPO can be enforced, overriding a child OU's "block inheritance."

![Visual of the GPO Processing Order](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Visual%20of%20the%20GPO%20Processing%20Order.png)

## Bounded by Configuration Rules

When a GPO is linked to an OU, all objects, users, or computers within that OU adhere to its configured rules. If a GPO is no longer needed for that OU, it can be unlinked. Note that unlinking a GPO doesn't delete it; deletion should be performed in the Group Policy Objects folder.

![Bounded by Configuration Rules](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Bounded%20by%20Configuration%20Rules.png)

## Consider the Real World Scenario

* Do you think it would be better to create local or domain GPOs? Why?
* Why would you want to apply a local GPO to a user's computer or their login?

## Knowledge Check

What is the processing order of a GPO?

A. Local, Site, Domain, OU

B. OU, Domain, Site, Local

C. Site, OU, Local, Domain

D. Domain, Local, Site, OU

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

## Summary

* A GPO is used within a domain to set user and computer configuration policies to help secure the domain and to maintain a uniform permission structure across the domain.
* Local Group Policy is used to manage a computer at the local level and has no central management, while a Domain Group Policy is centrally managed and can apply to all users and computers across the domain.
* The processing order of a GPO is Local, Site, Domain, and OU. Each level overrides the previous levels' policies, so link order is very important when setting up Group Policy. Inheritance can be blocked so that a parent OU does not override a child OU GPO. This can be negated with an 'enforced' setting in the parent OU.

# Group Policy Management Editor

Group Policy Management Editor is an important administrative tool used to ensure that a Group Policy is set up correctly. Documenting how the GPOs will be used and what settings are required across the domain are important steps that should be taken before editing them. Local policies can be configured, enabled, and disabled within the GPO editor. Administrators can utilize Group Policy Editor for tasks like:
* Setting desktop wallpaper themes.
* Controlling user-installed applications.
* Disabling removable devices (e.g., USB drives, CDs).
* Restricting access to the regedit tool.

## Editing a GPO

There are many other settings that can be modified using the Group Policy Management Editor.

![Editing a GPO](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Editing%20a%20GPO.png)

## User and Computer Configuration

These levels are organized in a hierarchical tree structure. Administrators navigate the tree to access and modify specific settings. There are two levels of configuration:
* Computer configuration
* User configuration

![User and Computer Configuration](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/User%20and%20Computer%20Configuration.png)

## Configuration Example

To prevent remote user logins, follow this path: Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > User Rights                Assignment >  Allow log on through Remote Desktop Services

![Configuration Example](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Configuration%20Example.png)

## GPO Management Editor Options

The GPO Management Editor offers key functions:
* Software Installation: Deploy software for users and computers during login or startup.
* Scheduled Script Execution: Set scripts to run at specific times like startup, shutdown, logon, or logoff.
* Password Policy Enforcement: Define password complexity, change frequency, and lockout policy.
* Application Control: Regulate user access and modification of applications.

![GPO Management Editor Options](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/GPO%20Management%20Editor%20Options.png)

## Consider the Real World Scenario

* Would using Group Policy Management Editor to set user password configurations to force users to create a complex password be an important step in securing the domain?
* What added value does Group Policy Management Editor provide to a domain administrator?

## Knowledge Check

To enable or disable settings within a GPO, ______ is used.

<details><summary>Answer</summary>
  <pre>
  Group Policy Management Editor
  </pre>
</details>

## Summary

* Group Policy Management Editor is a versatile and robust tool that can help secure a domain against both inside and outside attacks by configuring Group Policies created within the Group Policy Management Console.
* Group Policy Management Editor is used to edit GPOs within Active Directory domains.
* Within the Group Policy Management Editor, an administrator can enable, disable, and define more settings and set additional GPO security options.
* There are third-party applications that can be used to add even more functionality to the Group Policy Management Editor.