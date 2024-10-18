# Scenario:

Vulnerable Active Directory

During a recent audit, HIM Corp., a health insurance clearinghouse company, realized that their Active Directory domain was not set up securely. As a Cybersecurity Engineer, your task is to create a secure domain structure and enable Group Policy Objects (GPO) within Active Directory. The main issues identified are:
* Non-privileged accounts with access to permissions beyond their job duties.
* Users not in the correct security groups.

As a Cybersecurity Engineer, you need to know how to:

* Create groups within Active Directory.
* Assign the proper permissions to specific groups.
* Assign the correct users to their appropriate groups.
* Decide which GPO settings would benefit HIM Corp. and configure them within the AD domain.

Your goal is to devise a list of lessons learned from the original setup for Active Directory. Identify where the original admin may have overlooked the configuration and create an action plan detailing how to create a secure domain structure within Active Directory.

Keep in mind that restricting regular end users from certain administrative locations on their client workstations is a good security move. Work on both the computer configuration as well as the user configuration within Group Policy Management Editor to secure HIM Corp’s domain within AD.

## Task 1: Define the Dependencies

* What are the key factors that influence the scenario?
* What are the prerequisites required to understand the scenario?
* What are the main assumptions underlying the scenario?

Task 2: Assess the Needs

* What skills or knowledge are needed to successfully address the needs of the scenario?
* What are the different perspectives or viewpoints that should be considered when addressing the needs of the scenario?
* How can the scenario be evaluated to determine whether the identified needs have been effectively addressed?

##Task 3: Create an Implementation Plan

* What are the main steps required to implement the solution to the scenario?
* What potential challenges or obstacles may arise during the implementation process and how can they be overcome?
* How can the implementation plan be evaluated to determine whether the solution was effective in addressing the scenario?

# Lesson Companion

## Active Directory and Group Policy

Use this lesson companion to help you retain and synthesize the information that is integral to your progress. As you engage with the lesson material alongside your instructor, take note of key points and extract pertinent details.

## Active Directory (AD) Fundamentals

1. Why must active directories be as secure as possible?
2. When did active directories debut?
3. AD serves as the ______ required by the domain.
4. What are the three windows authentication concepts?
5. What do the three windows authentication concepts control?
6. What critical information does AD centralize?
7. What does AD allow network administrators to do?
8. What is the hierarchical organization structure in AD called and what does it contain?
9. Define the term forest.
10. What do object containers do?
11. What does ADUC manage?
12. When multiple domains are in one forest, what must be established between them for resources to be shared?
13. Fill in this chart describing the different kinds of trust:
* Transitive Trust | 
* Non-Transitive Trust | 
* One-Way Trust | 
* Two-Way Trust | 
14. What do X.509 certificates allow on the internet?
15. List the standard format for public key certificates and describe what they are used for.

## Active Directory (AD) Objects

1. What fields are mandatory when creating a user object within AD?
2. What does administration of the user object include?
3. What are profiles? Describe the two different types of profiles.
4. What are Active Directory groups?
5. Fill in the chart describing the different group scopes:
* Domain Local | 
* Global | 
* Universal | 

## GPO Introduction

1. What is Group Policy?
2. What are Group Policies used to set up?
3. Fill in the chart about the differences between policies and preferences:
* Policies | 
* Preferences | 
4. What does a server do once a GPO is created?
5. What is the default time for automatically syncing GPOs? Can this time be changed?
6. Fill in the chart about some of the main components used in Group Policy:
* Group Policy Management Console (GPMC) | 
* Domain Controller | 
* Group Policy Client | 
* Group Policy Datastore | 
* Administrative Templates | 
7. Give an example of a computer configuration GPO.
8. When are user configuration policies applied?
9. Give an example of a user configuration policy.

## GPO Management

1. Where can an administrator link a GPO?
2. Why should you use a GPO?
3. What is the difference between Local Group Policy and Domain Group Policy?
4. What happens if the processing order within Group Policy is set incorrectly?
5. How is the processing order determined?
6. What always overrides user configuration policies?
7. Who can block inheritance in an OU to prevent any higher-level OU policies from being applied?
8. What happens if inheritance is not blocked?
9. What happens once a GPO has been linked to an OU?
10. How can a GPO be unlinked from an OU?

## Group Policy Management Editor

1. What is an important step before editing GPOs?
2. List four examples of actions administrators can take using Group Policy Editor.
3. What are the two levels of configuration?
4. How can an administrator disable a user’s ability to log into the system remotely?
5. What is the advantage of using a third-party Group Policy Editor?