# Task 1

Use the shortcuts to switch to the Windows Client. Then, open Command Prompt (CMD) and execute the ping command to evaluate connectivity with the Windows Server referencing its machine name, "Windows_Server".

![Task 1](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Configuring%20Windows%20Firewall/Task%201.png)

# Task 2

Use the shortcuts to switch to the Windows Server and create a new GPO named ICMP Restriction. Associate the GPO with the Domain Controllers OU, and generate the Inbound Rule to prevent any connections through the ICMPv4 protocol. This policy configuration can be found ar Computer Configuration > Policies > Windows Settings > Security Settings > Windows Defender Firewall with Advanced Security. Apply the changes by executing gpupdate /force.

Note: Upon startup, the Windows Server will automatically initiate the Server Manager app. As this is the initial boot, essential services may require additional time load.

![Task 2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Configuring%20Windows%20Firewall/Task%202.png)

![Task 2-2](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Configuring%20Windows%20Firewall/Task%202-2.png)

![Task 2-3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Configuring%20Windows%20Firewall/Task%202-3.png)

# Task 3

Use the shortcuts to switch to the Windows Client and ascertain whether the ICMP protocol is effectively blocked on the Domain Controller by executing the ping command.

![Task 3](https://github.com/Justin-Boyd/MSA/blob/main/Images/Labs/Configuring%20Windows%20Firewall/Task%203.png)