# Scenario:

Create Dome Policies and Authenticate!

HIM Corp. is seeking to establish a robust set of Microsoft Windows Security policies that prioritize the confidentiality, integrity, and availability of their systems and data. To effectively achieve this goal, the organization employs the Windows Active Directory (AD) domain for centralized user management and access control. HIM Corp. recognizes the significance of secure communication and efficient authentication, which is why they aim to deploy both Kerberos and NTLM authentication protocols. This dual approach is particularly useful in scenarios involving external partners or legacy systems that might not support Kerberos authentication.

The integration of Kerberos and NTLM authentication within the Windows environment aligns with HIM Corp's objective to strike a harmonious balance between security and compatibility. By leveraging the advanced security features of Kerberos within their internal network, the organization can ensure a strong security posture. Concurrently, the inclusion of NTLM authentication facilitates interoperability with external systems and legacy devices.

As the Lead Cybersecurity Engineer, you have a few tasks:

* Building a program that enforces strong password requirements for all user accounts to prevent unauthorized access, such as implementing a Windows Security policy that enforces password complexity rules, like requiring a minimum length and a combination of uppercase and lowercase letters, numbers, and special characters.
* Create a new Account Management Policy, establish an Account Lockout Policy, and implement a Password Expiration Policy, in addition to formulating Local Security Policies.
* Configure HIM Corp systems to allow both Kerberos and NTLM authentication.
* Create an implementation plan to allow HIM Corp systems accept both Kerberos and NTLM authentication methods.
* Create a handbook to onboard future cybersecurity administrators to HIM Corp’s security policies. The handbook should be a resource explaining how and why HIM Corp. manages security measures for the company.

## Task 1: Define the Dependencies

* What are the key factors that influence the scenario?
* What ethical considerations must be taken into account when dealing with the scenario?
* What are the potential consequences of making certain decisions within the scenario?

## Task 2: Assess the Needs

* What is the purpose of the scenario and what needs does it aim to address?
* What resources are required to address the needs of the scenario and how can they be acquired?
* What are the potential risks or consequences of not addressing the needs of the scenario and how can they be mitigated?

## Task 3: Create an Implementation Plan

* What are the main steps required to implement the solution to the scenario?
* What priority should be given to tasks required to implement the solution?
* What stakeholders (e.g., customers, employees, shareholders, regulators) must be considered when implementing the solution and how can their needs be addressed?
* How can the implementation plan be evaluated to determine whether the solution effectively addressed the scenario?

# Lesson Companion

## Security Policies and Authentication

Use this lesson companion to help you retain and synthesize the information that is integral to your progress. As you engage with the lesson material alongside your instructor, take note of key points and extract pertinent details.

## Account Security Policies

1. What are the two account types in the access and permissions level?
2. What three things do privileged accounts typically include?
3. Fill in this sentence: The extensive access of privileged accounts presents a security risk if ______.
4. Who can disable the administrator account? How is it disabled?
5. What types of accounts should be used instead of administrator accounts?
6. What do non-privileged accounts typically include?
7. What are four best practices to implement for non-privileged accounts?
8. Why is it important to have a password policy in place?
9. What components make up a good password policy?
10. How do you maximize password policy effectiveness?
11. What is account lockout?
12. Why might an organization have an account lockout policy?
13. What happens if an account gets locked out?

## Local Security Policies

1. What is a local security policy?
2. What types of settings are included in a local security policy?
3. How do you configure local security policies?
4. What are software restriction policies?
5. Why is it important to test and verify the impact of the policies on the system?
6. List and describe two other local security policies.

## Additional Security Measures

1. What is security maintenance?
2. What are three examples of security-related issues that may pose a risk to an organization?
3. Why is it critical to conduct security maintenance?
4. List six ways an attack surface can be reduced.
5. What is the main objective of physical access security?
6. What are three physical access configurations?
7. What is system data security?
8. List and describe three additional security measures regarding file and drive encryption that should be considered.

## New Technology LAN Manager (NTLM) Authentication

1. What is NTLM?
2. Fill in the chart about the key purposes of NTLM authentication:
* User Authentication | 
* Single Sign-On | 
* Security | 
* Compatibility | 
3. What are the key purposes of NTLM authentication?
4. What is NTLMv2?
5. Fill in the chart about the key purposes of NTLMv2 authentication:
* Enhanced Security | 
* Protection Against Pass-The-Hash Attacks | 
* Extended Authentication Options | 
* Improved Compatibility | 
* Compliance With Security Standards | 
6. What is a pass-the-hash attack?
7. How does a PtH attack work?
8. List and explain three security risks of PtH.
9. What are some ways to mitigate PtH attacks?

## Kerberos Authentication

1. What is the purpose of Kerberos authentication?
2. Fill in the chart about the main components of the Kerberos authentication process:
* Key Distribution Center (KDC) | 
* Ticket Granting Ticket (TGT) | 
* Ticket Granting Service (TGS) | 
* Service Tickets | 
3. What are the four steps in the Kerberos authentication process?
4. What are the risks and impact of PtT attacks?
5. How can organizations mitigate risks and strengthen Kerberos authentication security?