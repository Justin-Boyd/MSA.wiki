# Task 1

Use ChatGPT to create a Powershell script with the following instructions:
1. Generate user accounts for five individuals: John, Jane, Zak, Joshua, and Tom.
2. Ensure these accounts are activated under the default folder. Use Pa$$w0rd123 as the password.
3. Set cyber.local as the domain name.
4. Make sure to include details on how to run the script on a Windows Server 2019 and how to bypass the execution policy.

```
# Set the domain name
$domainName = "cyber.local"

# Define user details
$users = @(
    @{Username="John"; Password="Pa$$w0rd123"},
    @{Username="Jane"; Password="Pa$$w0rd123"},
    @{Username="Zak"; Password="Pa$$w0rd123"},
    @{Username="Joshua"; Password="Pa$$w0rd123"},
    @{Username="Tom"; Password="Pa$$w0rd123"}
)

# Loop through each user and create them
foreach ($user in $users) {
    $username = $user.Username
    $password = ConvertTo-SecureString $user.Password -AsPlainText -Force

    # Create the user
    New-ADUser -Name $username -GivenName $username -Surname "User" -SamAccountName $username `
        -UserPrincipalName "$username@$domainName" -AccountPassword $password -Enabled $true

    Write-Host "User '$username' created and activated."
}
```

# Task 2

Open a notepad, and copy the script into a new file. Save the file on the Desktop and name the file create_users.ps1.

![Task 2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Automated%20Active%20Directory%20Objects%20Creation/Task%202.png)

# Task 3

Open Powershell with administrative privileges and execute the script from the Desktop.

Note: By default, Windows systems might not allow scripts to run. To change this, you can set the execution policy to allow execution of scripts with the following command Set-ExecutionPolicy bypass -Force

![Task 3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Automated%20Active%20Directory%20Objects%20Creation/Task%203.png)

# Task 4

Verify the creation of user accounts in the Active Directory Users and Computers console.

![Task 4](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Automated%20Active%20Directory%20Objects%20Creation/Task%204.png)