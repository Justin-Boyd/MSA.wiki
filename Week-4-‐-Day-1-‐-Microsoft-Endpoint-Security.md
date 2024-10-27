# Host Encryption

## Encrypting the Drive

The primary purpose of encryption is to ensure the confidentiality and integrity of sensitive data stored on a computer or transmitted over networks. Encryption prevents data from being read or used without a corresponding decryption key, even if it is intercepted or gets into the wrong hands. Encryption helps prevent unauthorized access, data breaches, identity theft, and other malicious activities.

## What Are Encryption Algorithms?

Encryption algorithms are mathematical formulas or procedures used to transform plaintext (unencrypted data) into ciphertext (encrypted data). These algorithms determine how the data is manipulated and scrambled to make it unreadable to unauthorized parties. Encryption algorithms are designed to be computationally complex, making it extremely difficult to reverse-engineer or decipher the encrypted data without the corresponding decryption key.

## Encryption Keys

Encryption keys are essential in the encryption and decryption processes as they are responsible for converting plaintext into ciphertext and vice versa. The encryption key determines the specific transformation applied by the encryption algorithm, enabling authorized parties to decrypt and access the encrypted data.

## Types of Encryption Keys

There are two primary types of encryption keys:

Symmetric Keys
* Also known as secret keys, symmetric keys use the same key for both encryption and decryption processes. The key is shared between the sender and the recipient and must be kept secure and confidential.
* Symmetric key encryption algorithms are generally faster than asymmetric algorithms, but require a secure method for key exchange.
* AES is a widely used symmetric key encryption algorithm. In this approach, the same key is utilized for both encrypting and decrypting data. For instance, when Company A wants to send sensitive information to Company B, they both employ the same secret key to ensure secure communication. However, they must establish a secure channel to exchange this key.

Asymmetric Keys 
* Also called public-private key pairs, asymmetric keys use a pair of mathematically related keys: A public key for encryption and a private key for decryption.
* The public key is freely distributed and can be used by anyone to encrypt data intended for the owner of the private key. Only the private key holder can decrypt the encrypted data.
* Asymmetric key encryption algorithms provide secure key exchange and enable digital signatures.
* RSA is a widely used asymmetric key encryption algorithm that exemplifies the application of asymmetric key encryption. It employs a pair of keys: A public key for encrypting information and a private key for decryption.

## Generating Encryption Keys

Encryption keys are typically generated using strong, random number generators to ensure their unpredictability and security. Encryption keys are typically 
generated using strong, random number generators to ensure their unpredictability and security.

![Generating Encryption Keys](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week4/Generating%20Encryption%20Keys.png)

## What Is Bitlocker?

Today, data security is of paramount importance, especially in the face of increasing cyberthreats. One effective way to safeguard sensitive information is by using encryption. Bitlocker, developed by Microsoft, is a full disk encryption feature available in Windows operating systems. It provides a robust and straightforward solution to protect data on computers and external storage devices. Bitlocker can be utilized for both full disk encryption, which refers to the encryption of an entire disk or volume including the operating system, applications, and data files, and for "Used Disk Space Only" encryption, which only encrypts the data currently written to the disk.

## Some Key Features of Bitlocker

Bitlocker uses symmetric key encryption to protect data. It integrates seamlessly with Windows operating systems, ensuring ease of use and management. Bitlocker supports multiple authentication methods, such as TPM (Trusted Platform Module) chips, PINs, USB keys, and network unlock. Bitlocker provides secure encryption for both internal and external storage devices, including hard drives, solid-state drives (SSDs), and USB drives.

## Benefits of Using Bitlocker

There are a few key benefits to using Bitlocker, such as:
* Data Protection - Bitlocker encrypts the entire disk, making it extremely difficult for unauthorized individuals to access and decrypt the data.
* Data Integrity - Bitlocker ensures the integrity of data by preventing unauthorized modifications or tampering.
* Compliance - Bitlocker aids in meeting data security requirements mandated by regulations such as HIPAA and GDPR.
* Seamless Integration - Bitlocker seamlessly integrates with the Windows operating system, requiring minimal user intervention while providing a consistent user experience.

## Enabling Bitlocker

Bitlocker can be enabled through the Windows Control Panel or Group Policy settings. To use Bitlocker, a computer must have a compatible TPM chip or use alternative authentication methods. Bitlocker offers different modes, such as TPM-only, TPM+PIN, and TPM+USB key, allowing organizations to choose the level of security and convenience that best suits their needs.

![Enabling Bitlocker](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week4/Enabling%20Bitlocker.png)

## Recovery Keys

Managing Bitlocker recovery keys is crucial for maintaining the integrity and accessibility of encrypted data. The recovery key serves as a backup plan to regain access to encrypted drives in case of emergencies, such as forgotten passwords, hardware failures, or system issues.

## Key Reasons to Manage Bitlocker Recovery Keys

* Data Recovery - Bitlocker recovery keys provide a means to recover encrypted data in case the original authentication method, such as a password or smart card, fails or becomes inaccessible. Without a recovery key, the encrypted data may be permanently lost.
* Disaster Recovery - In the event of system failures, hardware malfunctions, or operating system corruption, the recovery key allows authorized personnel to restore access to the encrypted drive, facilitating business continuity and minimizing downtime.
* User Support - Managing recovery keys is vital for providing efficient user support. When users forget their BitLocker passwords, the recovery key can be used to assist them in regaining access to their encrypted drives without compromising security.
* Regulatory Compliance - Many compliance standards and regulations require organizations to manage and secure recovery keys as part of their data protection practices. Proper management ensures compliance with data protection regulations, such as HIPAA or GDPR.

## Methods to Manage Bitlocker Recovery Keys

While there are many ways to manage Bitlocker recovery keys, some of the most common methods include:
* Saving to a File - During the BitLocker encryption process, users can choose to save the recovery key to a file. This file can be stored securely, such as on a separate removable drive, in a safe, or in an encrypted storage system. It is important to keep the recovery key file in a location that is easily accessible to authorized personnel, but protected from unauthorized access.
* Printing the Recovery Key - Bitlocker also provides the option to print the recovery key, which generates a paper copy containing the necessary key information. The printed copy should be stored in a secure physical location, such as a locked cabinet or a safe, to prevent unauthorized access.
* Active Directory (AD) Integration - In an enterprise environment, organizations can leverage Active Directory to centrally manage Bitlocker recovery keys. By integrating Bitlocker with Active Directory, recovery keys can be automatically backed up and stored in AD, providing a secure and centralized recovery key management solution.

## Consider the Real World Scenario

* How would using Bitlocker to encrypt HIM Corp. drives benefit the company?
* Which key recovery method would you choose? Why?

## Knowledge Check

Which types of encryption can Bitlocker be used for?

A. Used Disk Space Only, Full-disk

B. Symmetric, Asymmetric

C. Public, Private

D. File, Folder

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

## Summary

* Encryption algorithms determine the transformation applied to data during encryption, while encryption keys control the encryption and decryption processes. The combination of a specific algorithm and a corresponding encryption key ensures the confidentiality and security of sensitive information.
* Bitlocker is a powerful encryption tool offered by Microsoft that provides full-disk encryption, ensuring the confidentiality, integrity, and security of data.
* Managing Bitlocker recovery keys is vital for data recovery, disaster resilience, user support, and regulatory compliance.

# AppLocker

In today's digital landscape, organizations face increasing challenges in protecting their systems from malicious software and unauthorized applications. Applocker is a built-in feature in Microsoft Windows that provides a powerful solution to enhance application security within the corporate environment. Applocker, introduced in Windows 7 and continuing in subsequent versions, controls the execution of applications. It allows organizations to define and enforce policies that specify which applications are allowed to run and which are blocked or restricted.

## Key Features and Capabilities of AppLocker

* Application Control - Applocker offers granular control over applications by allowing or blocking their execution based on various criteria, including file paths, file hash values, publisher information, and digital signatures.
* Rule-Based Policies - Applocker allows administrators to create policies based on rules that define which applications are permitted or denied based on specific attributes.
* Flexible Rule Creation - Applocker provides flexibility in creating rules, thereby enabling administrators to create rules based on file attributes, such as file name, publisher, or version.
* Different Rule Types  -Applocker supports several rule types, including executable rules, Windows Installer rules, script rules, and DLL rules, allowing organizations to control a wide range of application types.

## Benefits of Using AppLocker

* Enhanced Security - Applocker helps prevent the execution of unauthorized or malicious applications, reducing the risk of malware infections and unauthorized system changes.
* Policy Consistency - Applocker ensures consistent application control across the organization by enforcing standardized policies and by minimizing the risk of configuration drift and unauthorized software installations.
* Granular Control - Applocker enables organizations to implement fine-grained control over application execution, allowing administrators to define specific rules based on their unique security requirements.
* Reduced Administrative Overhead - By using Applocker, organizations can automate application control, reducing the need for manual intervention and streamlining the management of authorized applications.

## Implementing AppLocker Policies

To implement Applocker policies, you must do the following:
* Policy Creation - Administrators can create Applocker policies using the Group Policy Management Console or through Windows PowerShell cmdlets.
* Rule Definition - Applocker policies are created by defining rules that specify which applications are allowed or denied based on file attributes, publisher information, or digital signatures.
* Rule Enforcement - Once the policies are defined, they can be enforced on client computers, ensuring that only authorized applications are executed.
* Testing and Fine-Tuning - To avoid unintended restrictions or compatibility issues, it is essential to thoroughly test and fine-tune AppLocker policies before deploying them to production environments.

## Turn on AppLocker

Application Identity is a policy used to identify applications. The policy should be set to automatic for Applocker usage. This setting enforces the activation of Applocker in applications.
* Step 1: Open the Group Policy Management Console on the domain controller.
* Step 2: Right-click on Default Domain Policy and choose Edit.
* Step 3: Navigate to Computer Configuration > Policies > Windows Settings > Security Settings > System.
* Step 4: Select 'Services' and double-click on 'Application Identity' to open it.
* Step 5: Select the 'Define this policy' setting and ensure that the Automatic button is filled in.
* Step 6: Click Apply and Ok.

![Turn on AppLocker](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week4/Turn%20on%20Applocker.png)

## AppLocker Scenario

As the Lead Cybersecurity Administrator, HIM Corp. has requested that you implement Applocker to control application execution on Windows devices. The following scenario describes a specific application and the required Applocker rules:
* Application: "Firefox Web Browser"
* Objective: Allow the "Firefox Web Browser" to run on all Windows devices within the domain while denying the execution of the Chrome Web Browser and any other unauthorized applications.

## AppLocker Allow Rule for Firefox

Allow Rule for "Firefox Web Browser":
* Rule Type: Executable
* Path: C:\Program Files\Mozilla Firefox*
* Action: Allow
* Explanation: The allow rule allows any executable file located within the "C:\Program Files\Mozilla Firefox" directory, which is the default installation path for the Firefox Web Browser. By specifying the path and setting the action to "Allow," the rule permits the execution of the Firefox Web Browser.

## AppLocker Deny Rule for Chrome

Deny Rule for "Chrome Web Browser'':
* Rule Type: Executable
* Path: C:\Program Files\Google\Chrome*
* Action: Deny
* Explanation: This rule denies the execution of any executable files located within the "C:\Program Files\Google\Chrome" directory, preventing the Chrome Web Browser from running on any Windows devices within the domain environment.

## Implementing AppLocker Rules

To implement the Applocker rules, follow these general steps:
1. Open the Group Policy Management Console on the domain controller.
2. Create a new Group Policy Object (GPO) or edit an existing one that applies to the target Windows devices.
3. Navigate to Computer Configuration > Policies > Windows Settings > Security Settings > Application Control Policies > App Locker.
4. Create the "Allow" rule for the "Firefox Web Browser" by specifying the appropriate rule type, path, and action.

![Implementing AppLocker Rules](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week4/Implementing%20Applocker%20Rules.png)

5. Create the "Deny" rule for the Chrome Web Browser by specifying the rule type as "Executable," setting the path to "C:\Program Files\Google\Chrome*", and selecting the action as "Deny."
6. Apply both the "Allow" and "Deny" GPOs to the desired organizational units (OUs) or devices within the domain.
7. Test the Applocker rules on a test device to ensure that the "Firefox Web Browser" is allowed while the Chrome Web Browser and unauthorized applications are denied.
8. Monitor and refine the Applocker rules based on the organization's requirements and feedback from end users.

![Implementing AppLocker Rules](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week4/Implementing%20Applocker%20Rules%202.png)

![Implementing AppLocker Rules](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week4/Implementing%20Applocker%20Rules%203.png)

## Evaluating Policies

To evaluate whether Applocker policies meet specific security requirements for a domain environment, follow these steps:
* Understand the Security Requirements - Review the specific security requirements defined for the domain environment. This may include considerations such as whitelisting approved applications, restricting unauthorized software, preventing malicious code execution, and enforcing policy consistency.
* Assess the Existing Applocker Policies - Examine the current set of Applocker policies that are in place within the domain environment. Evaluate whether these policies align with the defined security requirements and provide the desired level of application control and security.
* Policy Analysis - Analyze each Applocker policy and rule to determine its effectiveness in meeting the security requirements. Consider the rule types, such as executable, Windows Installer, script, or DLL, and assess whether they are appropriate for the organization's needs.
* Rule Coverage - Evaluate the coverage of the rules in relation to the approved applications and other potential security risks. Ensure that the policies cover all relevant file paths, file hashes, publishers, and other attributes that are critical for maintaining a secure application environment.
* Testing and Validation - Conduct testing on representative systems or devices within the domain environment to validate the effectiveness of the Applocker policies. Verify that the policies allow authorized applications to run while blocking unauthorized or malicious software. Monitor any potential false positives or false negatives during the testing phase.
* Compliance Check - Assess whether the Applocker policies comply with any applicable regulatory requirements or industry standards that the organization needs to adhere to, such as HIPAA, PCI DSS, or GDPR. Verify that the policies align with the specific requirements outlined in these regulations.
* Regular Review and Updates - Applocker policies should be periodically reviewed and updated to ensure that they remain effective against emerging threats and changing security requirements. Evaluate whether the existing policies have a process in place for regular review and consider whether any adjustments or additions are needed.
* Documentation and Reporting - Maintain proper documentation of the AppLocker policies, including the security requirements they address, the rules in place, and any exceptions or modifications. Ensure that there is a reporting mechanism to track policy violations or attempted unauthorized application executions.

## Consider the Real World Scenario

* Given HIM Corp's health insurance data environment, what applications might be best to deny users the ability to install?
* What other application restrictions would you implement?

## Knowledge Check

Applocker is used to enforce policies that allow or deny certain applications from being run in the domain.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Applocker is a powerful application control feature available in Microsoft Windows, providing organizations with enhanced security and control over application execution within the corporate environment.
* By implementing Applocker, organizations can enforce policies that only allow authorized applications, reducing the risk of malware infections, unauthorized software installations, and other security breaches.
* It is important to regularly review and update Applocker policies as needed to maintain an effective and secure application control framework.

# Windows Firewall

Windows Firewall is a host-based firewall solution included in Microsoft Windows operating systems. It acts as a barrier between the host computer and potential threats from the internet or local network by monitoring and controlling inbound and outbound network traffic to and from the host.

## Key Features and Capabilities of Windows Firewall

* Packet Filtering - Windows Firewall examines network packets and filters them based on predefined rules, allowing or blocking traffic based on criteria such as source/destination IP addresses, ports, protocols, and packet contents.
* Inbound and Outbound Protection - Windows Firewall provides both inbound and outbound protection. Inbound protection filters incoming traffic from external sources, while outbound protection monitors and controls traffic leaving a computer or network.
* Advanced Security Options - Windows Firewall offers advanced security options, such as configuring specific rules for different network profiles (domain, private, public), creating custom rules for specific applications or services, and enabling or disabling notifications for firewall events.
* Integration with Security Profiles - Windows Firewall integrates with Windows Security profiles, such as Domain, Private, and Public, allowing users to define different firewall settings based on the network location and associated security requirements.
* Logging and Auditing - Windows Firewall can log firewall events and network activity, providing valuable information for monitoring and troubleshooting network security issues.

## Benefits of Using Windows Firewall

* Network Protection - Windows Firewall provides a crucial layer of defense by filtering and blocking unauthorized network traffic, helping prevent unauthorized access, malware, and other threats.
* Application Control - With Windows Firewall, users can control inbound and outbound network access for specific applications, only allowing authorized applications to communicate over the network and preventing potential threats from accessing or exploiting vulnerable applications.
* Network Visibility - Windows Firewall's logging and auditing capabilities offer insights into network activity, enabling users to identify suspicious or malicious behavior so that they can take appropriate action.
* Ease of Use and Integration - Windows Firewall seamlessly integrates into the Windows operating system, making it easy to configure and manage. It can be centrally managed through Group Policy for large-scale deployments in enterprise environments.

![Benefits of Using Windows Firewall](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week4/Benefits%20of%20Using%20Windows%20Firewall.png)

## Firewall Configuration

Windows Firewall can be accessed through the Windows Security settings or the Control Panel. Advanced configuration options are available in the Windows Defender Firewall with Advanced Security console. Administrators can define inbound and outbound rules based on specific criteria, such as port numbers, protocols, IP addresses, or applications. Windows Firewall allows different rule sets to be defined for different network profiles, enabling granular control based on the network's security requirements. It is important to regularly monitor Windows Firewall logs, review and update rules as needed, and apply the latest security updates to ensure ongoing protection.

![Firewall Configuration](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week4/Firewall%20Configuration.png)

## Configure Windows Firewall Settings via Group Policy

Windows Firewall settings can be configured and deployed using Group Policy, allowing administrators to define consistent firewall rules and configurations across the domain.
* Create a Group Policy Object (GPO) - Use the Group Policy Management Console (GPMC) to create a new GPO or to modify an existing one that contains the Windows Firewall settings.

Navigate to Windows Firewall Settings
* In the GPMC, locate the Windows Firewall with Advanced Security settings under Computer Configuration > Policies > Windows Settings> Security Settings> Windows Firewall with Advanced Security.

![Configure Windows Firewall Settings via Group Policy](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week4/Configure%20Windows%20Firewall%20Settings%20via%20Group%20Policy.png)

* Configure Inbound and Outbound Rules - Define inbound and outbound rules according to the desired network security requirements. Specify criteria such as ports, protocols, IP addresses, and application paths to allow or block traffic.
* Customize Profiles - Tailor the firewall rules for different network profiles (Domain, Private, Public) based on the specific security requirements for each profile.
* Fine-Tune Advanced Settings - Adjust advanced settings such as logging, notifications, and connection security rules to further refine the Windows Firewall configuration.
* Link the GPO to the Domain or Organizational Units (OUs) - Associate the GPO with the appropriate domain or OUs containing the target computers.

## Summary

* Windows Firewall is a network security tool in Microsoft Windows that monitors and controls inbound and outbound traffic by examining network packets and applying rules based on factors like IP addresses, ports, and content.
* It offers both inbound and outbound protection and advanced options, including custom rules for different network profiles and applications, as well as the ability to configure notifications.
* Windows Firewall integrates with Windows Security profiles, allowing customized settings based on network location and security requirements.
* It logs events and network activity for monitoring and troubleshooting.
* Configuration can be done through Group Policy and linked to domain or organizational units.