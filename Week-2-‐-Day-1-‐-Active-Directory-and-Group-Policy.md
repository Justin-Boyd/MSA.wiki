# Active Directory (AD) Fundamentals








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