# Task 1

On the Windows Server, Access Group Policy Management and edit the Default Domain Policy. Make the default password policy settings at the domain level as specified below:
* Set the Minimum password length to 10 characters.
* Ensure that the Password must meet complexity requirements option is enabled.
* Set the Enforce password history to 3.

The policy configuration can be found at Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies.

Note: Upon startup, the Windows Server will automatically initiate the Server Manager app. As this is the initial boot, essential services may require additional time load.

![Task 1](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/User%20Password%20Policies/Task%201.png)

# Task 2

On the same window, change the default Account lockout policy configuration assigned to the domain level to meet the following requirements:
* Set the Account lockout threshold to five invalid login attempts.
* Set the Account lockout duration to five minutes.

Note: The policy configuration can be found at Computer Configuration > Policies > Windows Settings > Security Settings > Account Lockout Policy. To apply the new policy, open CMD and execute the gpupdate /force command.

![Task 2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/User%20Password%20Policies/Task%202.png)

# Task 3

After receiving a message that the update was successfully updated, verify the Password Policies and Account Lockout Policy manually.
1. Open Active Directory Users and Computers and select Worker1 user under the Users OU.
2. Use the Reset Password feature to reset Worker1's password to Pa$$w0rd!, which does not fit the new password policy and will be accompanied by an error message.
3. Repeat the same process with the password that matches the password policy configuration. Use Presto123! as the new password.
4. Verify the password was changed, use the shortcut to switch to the Windows Client, and establish an RDP connection using the "Worker1 RDP" shortcut on the Desktop, log in with the new password.
5. To verify the Account Lockout configuration, exit from the RDP and log in again while forcing an account lockout by inputting five incorrect passwords.

![Task 3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/User%20Password%20Policies/Task%203.png)

![Task 3-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/User%20Password%20Policies/Task%203-2.png)

![Task 3-3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/User%20Password%20Policies/Task%203-3.png)