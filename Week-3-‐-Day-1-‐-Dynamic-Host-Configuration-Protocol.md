# DHCP Introduction

## Who Needs an IP address?

Since the early 1980s, IP addresses have connected systems (clients and servers) to networks. They serve two main functions:
* Identifying host systems by assigning an IP address to their network interface.
* Identifying the network itself.

There are two different IP versions: IPv4 and IPv6.

## What is Dynamic Host Configuration Protocol (DHCP)?

Dynamic Host Configuration Protocol (DHCP) is the protocol responsible for assigning an IP address to each system on the network. DHCP, dynamically or automatically, assigns an IP address directly to a network interface card (NIC}. DHCP can be implemented in small or large local area networks (LANs).

## Why Use DHCP?

Using DHCP helps network administrators ensure that the correct network information is on every system. This helps eliminate the human-error factor that can occur when using static or manual IP configuration.

## Benefits of DHCP Over Manual Configuration

DHCP
* IP addresses are assigned automatically upon computer start up.
* Correct configuration information is ensured.
* Client configuration is updated automatically.
* A common source of network issues is eliminated as change in computer location does not involve additional administrative effort.

Manual (Static) IP Configuration
* IP addresses are entered manually for each computer.
* IP addresses may be entered incorrectly.
* Client configuration is not updated automatically which may result in communication and networking issues.
* Changes in computer location involve additional administrative effort.

## DORA Process

DHCP servers assign IP addresses to clients in four steps:
1. Discover - The client must find an available DHCP server to obtain an IP address. The client will broadcast a UDP message to discover if there is an available DHCP server to lease an IP address from.
2. Offer - The DHCP server then offers the client an IP address. The DHCP server responds directly to the client. This is called unicast message or one-to-one.
3. Request - The client sends a request to claim the offered IP. Initial requests are broadcast, renewals are unicast to the known server.
4. Acknowledgement - The DHCP server acknowledges the lease of the IP address to the client for the set amount of lease time. This message is also a unicast message.

* Discovery - The client broadcasts a DHCPDISCOVER message.
* Offer - DHCP replies with a DHCPOFFER.
* Request - The client sends a DHCPREQUEST.
* * Broadcast: Initial lease requests are broadcast to all DHCP servers. 
* * Unicast: Lease renewals are sent directly to the known server.
* Acknowledgement - The server broadcasts a DHCPACK message.

## Why Does DHCP Lease IP Addresses?

If a client leaves the network, DHCP leases allow the IP address to be leased to another client. This ensures that the DHCP server always has IP addresses available to distribute when requested. An IP address lease can be automatically renewed by the client after 50% of the lease time has passed.

## DHCP Lease Renewal

* The client sends a DHCPREQUEST packet to the original DHCP server.
* If available, the server responds with DHCPACK, allowing the client to use the IP.
* If not, the client keeps its IP until 87.5% of the lease time, then sends DHCPDISCOVER to find a new server.

A lease can also be manually updated using CMD and the ipconfig /renew command.

![DHCP Lease Renewal](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/DHCP%20lease%20Renewal.png)

## DHCP Lease Period

A DHCP server only leases an IP address for a certain amount of time. The Microsoft DHCP Server default lease time is eight days. This can be manually set to as short or as long as desired. Shorter leases increase network traffic due to clients requesting lease renewals more often.

## Consider the Real World Scenario

* Would it be beneficial to use a DHCP server at HIM Corp? Why or why not?
* How long would you set the lease time for the IP addresses and why?

## Knowledge Check

What is the four step DHCP process called?

A. MIKE

B. DORA

C. MAXI

D. RICK

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

How long is the Microsoft default DHCP lease?

A. 7 days

B. 5 days

C. 8 days

D. 6 days

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

## Summary

* DHCP is the protocol responsible for assigning an IP address to each system on the network.
* DHCP helps network administrators prevent the human-error factor that can occur when using static or manual IP configuration.
* The four step DORA process describes how a client gets an IP address from the DHCP server.
* A DHCP lease is normally renewed automatically by the client, but can also be renewed manually within the command prompt screen.

# DHCP Installation

## Installing DHCP

Before beginning any role installations for DHCP, ensure that your server has been assigned a static IP address that will not change. This is important so that clients can communicate with the server when needed. As with all installations in Windows Server, start in Server Manager for the DHCP installation. Click Manage, Add Roles and Features.

![Installing DHCP](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Installing%20DHCP.png)

## Checking the DHCP Server Role

On the next page, click Next.

![Checking the DHCP Server Role](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Checking%20the%20DHCP%20Server%20Role.png)

## Role-Based or Feature-Based Installation

Make sure the radio button next to Role-based or feature-based installation is checked and click Next.

![Role-Based or Feature-Based Installation](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Rols-Based%20or%20Feature-Based%20Installation.png)

Click Next after ensuring Server1 is chosen in the server pool.

![Role-Based or Feature-Based Installation](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Rols-Based%20or%20Feature-Based%20Installation%202.png)

## Checking the DHCP Server Box

In the Roles list, check the DHCP Server role and click Next.

![Checking the DHCP Server Box](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Checking%20the%20DHCP%20Server%20Box.png)

When the Add Roles and Features Wizard box pops up, click Add Features.

![Checking the DHCP Server Box](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Checking%20the%20DHCP%20Server%20Box%202.png)

## Ensuring the Correct Checks

Click Next on the following screen.

![Ensuring the Correct Checks](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Ensuring%20the%20Correct%20Checks.png)

Do not click on any choices on this page, just click Next at the bottom.

![Ensuring the Correct Checks](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Ensuring%20the%20Correct%20Checks%202.png)

## Ending the Installation

Click Next.

![Ending the Installation](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Ending%20the%20Installation.png)

Click Install and wait for the installation to end.

![Ending the Installation](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Ending%20the%20Installation%202.png)

## Completing Post-Deployment

DHCP server setup requires additional steps after installation. DHCP servers need authorization to assign IP addresses. This ensures only approved servers can provide clients with correct addresses, preventing unauthorized ones. Authorization is part of Active Directory domain DHCP configuration. An AD enterprise admin group member must authorize the DHCP server.

## Completing DHCP Configuration

Click the blue link that says Complete DHCP configuration.

![Completing DHCP Configuration](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Completing%20DHCP%20Configuration.png)

Then, click Next.

![Completing DHCP Configuration](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Completing%20DHCP%20Configuration%202.png)

## Commit and Close Post Installation

Click Commit.

![Commit and Close Post Installation](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Commit%20and%20Close%20Post%20Installation.png)

Click Close once the post install configuration steps read Done.

![Commit and Close Post Installation](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Commit%20and%20Close%20Post%20Installation%202.png)

## Security Groups in DHCP

When you authorize a DHCP server, it creates two new security groups:
1. DHCP Administrators Group: Members possess full rights to the DHCP server, allowing them to make changes within the DHCP service.
2. DHCP Users Group: Members can view server settings and connected devices but lack the rights to make any changes to the DHCP server or service.

## Consider the Real World Scenario

* What would happen to the network at HIM Corp. if the DHCP server failed?
* How would you ensure that the DHCP service is always available?

## Knowledge Check

The server hosting DHCP services needs to have a static IP address assigned to it.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

Which security groups are created when a new DHCP server is authorized in AD? (choose two)

A. DHCP Security

B. DHCP Administrators

C. DHCP Users

D. DHCP Group

<details><summary>Answer</summary>
  <pre>
  B & C
  </pre>
</details>

## Summary

* Installation of DHCP services is done through the Server Manager application and Wizard.
* After the installation of the DHCP service, a post configuration needs to be completed to authorize the DHCP server to lease IP addresses to clients on the network.
* The DHCP administrator and DHCP user security groups are necessary for different levels of security administration.
* One level (users) can view, but not make changes, while the top level (administrators) is where any required changes happen.

# DHCP Configuration

## What is DHCP Scope?

A DHCP scope defines a range of available IP addresses for the server to assign during leasing. Scopes provide essential client settings, including:
* IP address and subnet mask for local network access.
* Default gateway for inter-network communication.
* DNS address for internet system access.

## Creating the First Scope

To create the first scope within Server Manager, click Tools > DHCP.

![Creating the First Scope](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Creating%20the%20First%20Scope.png)

In the DHCP Console:
1. Expand the > on the left of the server1.
2. Click on IPv4.
3. Right-click on IPv4.
4. Choose New Scope.

![Creating the First Scope](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Creating%20the%20First%20Scope%202.png)

## Entering Name of New Scope

Click Next. Then, enter a name for the new scope and click Next.

![Entering Name of New Scope](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Entering%20Name%20of%20New%20Scope.png)

## New Scope Starting and Ending IP Addresses

Enter in the starting and ending IP addresses for the new scope, as well as the subnet mask length. This should be decided before the DHCP installation and documented in network documentation for future reference.

![New Scope Starting and Ending IP Addresses](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/New%20Scope%20Starting%20and%20Ending%20IP%20Addresses.png)

## Adding Exclusions

If any exclusions are needed, add them into the Add Exclusions and Delay section and then click Add. An exclusion is an IP address within the scope that the DHCP server is not to lease out to a client.

![Adding Exclusions](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Adding%20Exclusions.png)

Then, click Next.

![Adding Exclusions](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Adding%20Exclusions%202.png)

## Setting the Lease Duration

Set the lease duration if you want it to be valid for more or less time than the default of eight days. Then, click Next.

![Setting the Lease Duration](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Setting%20the%20Lease%20Duration.png)

## Setting Default Gateway and Other Network Choices

Click Next on this page. The options for default gateway and other network choices are made here.

![Setting Default Gateway and Other Network Choices](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Setting%20Default%20Gateway%20and%20Other%20Network%20Choices.png)

## Adding Default Gateway IP

The default gateway IP is added here. This is normally the router that sends traffic to and from other networks to the local network. Enter in the IP of the gateway and click Add. Then, click Next.

![Adding Default Gateway IP](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Adding%20Default%20Gateway%20IP.png)

## Entering Domain and IP Addresses

In the DNS server area, the parent domain will normally auto-populate if DNS services are already configured on the server. If they are not, enter the domain and IP address. Then, click Next.

![Entering Domain and IP Addresses](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Entering%20Domain%20and%20IP%20Addresses.png)

## Activating New Scope

The new scope needs to be activated to be used. Click Next to select Yes, I want to activate this scope now. Then, click Finish.

![Activating New Scope](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Activating%20New%20Scope.png)

## Viewing the New Scope

You should see the new scope that is created and it should show that its status is Active.

![Viewing the New Scope](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Viewing%20the%20New%20Scope.png)

## DHCP Reservations

DHCP Reservations simplify network management by providing fixed addresses for vital services like printers and servers, eliminating the need for manual configuration. The DHCP reservation system makes managing remote and branch offices from a single console easier and more efficient than setting static IP addresses on each physical system. A downside to using reservations is that if the DHCP server is down, the system will also be down as itcannot get anlP address.

## Setting a Reservation

1. Click on the > next to 'Scope [10.0.0.0] Cyber Scope' to view the full menu.
2. Click on Reservations.
3. Right-click on Reservations and select New Reservation.

![Setting a Reservation](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Setting%20a%20Reservation.png)

## Entering a Reservation Name

In the New Reservation pop-up, enter the Reservation name, IP address to assign to the Reservation, and the MAC address (physical address). Then click on Add.

![Entering a Reservation Name](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Entering%20a%20Reservation%20Name.png)

![Entering a Reservation Name](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Entering%20a%20Reservation%20Name%202.png)

## Finding the MAC Address

If you need to find the MAC address, go to a CMD prompt and run the command:
```
ipconfig /all
```
The MAC address is the Physical Address.

![Finding the MAC Address](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Finding%20the%20MAC%20Address.png)

## DHCP Filters and Security

DHCP filtering provides security to your network by filtering untrusted DHCP messages from rogue DHCP servers that are outside of the trusted network. DHCP can also filter clients based on MAC addresses to allow or deny IP distribution based on the client's MAC address. As with any allow/deny list, deny will always take precedence over an allow list, meaning that it will always override an allow statement if the conditions match.

## Why Ensure Correct DHCP Server Configuration?

Correct DHCP server and scope settings are vital for network performance. For example, an incorrect subnet mask can cause communication between systems to fail. Always position the DHCP server behind a firewall since it doesn't require internet access. Close any unnecessary ports on the DHCP server for enhanced security.

![Why Ensure Correct DHCP Server Configuration?](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week3/Why%20Ensure%20Correct%20DHCP%20Server%20Configuration.png)

## Summary

* DHCP scope includes network information, such as the default gateway, DNS server, and the subnet mask.
* DHCP reservations can be used to tie a specific MAC address to a specific IP address, ensuring that the system always has the same IP address, even after a reboot.
* For peak performance and highest security, use DHCP filtering to shield the network from unwanted outside DHCP devices. Filters can be used to allow or deny a client DHCP services based on the MAC address.