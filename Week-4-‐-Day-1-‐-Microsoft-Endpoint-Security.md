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



![Enabling Bitlocker](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week4/Enabling%20Bitlocker.png)

## Recovery Keys



## Key Reasons to Manage Bitlocker Recovery Keys



## Methods to Manage Bitlocker Recovery Keys



## Consider the Real World Scenario



## Knowledge Check

a

<details><summary>Answer</summary>
  <pre>
  l
  </pre>
</details>

## Summary



# AppLocker



## Key Features and Capabilities of AppLocker



## Benefits of Using AppLocker



## Implementing AppLocker Policies



## Turn on AppLocker



![Turn on AppLocker](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week4/Turn%20on%20Applocker.png)

## AppLocker Scenario



## AppLocker Allow Rule for Firefox



## AppLocker Deny Rule for Chrome



## Implementing AppLocker Rules



![Implementing AppLocker Rules](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week4/Implementing%20Applocker%20Rules.png)



![Implementing AppLocker Rules](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week4/Implementing%20Applocker%20Rules%202.png)

![Implementing AppLocker Rules](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week4/Implementing%20Applocker%20Rules%203.png)



## Evaluating Policies



## Consider the Real World Scenario



## Knowledge Check

a

<details><summary>Answer</summary>
  <pre>
  l
  </pre>
</details>

## Summary



# Windows Firewall



## Key Features and Capabilities of Windows Firewall



## Benefits of Using Windows Firewall



![Benefits of Using Windows Firewall](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week4/Benefits%20of%20Using%20Windows%20Firewall.png)

## Firewall Configuration



![Firewall Configuration](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week4/Firewall%20Configuration.png)

## Configure Windows Firewall Settings via Group Policy



![Configure Windows Firewall Settings via Group Policy](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week4/Configure%20Windows%20Firewall%20Settings%20via%20Group%20Policy.png)



## Summary

