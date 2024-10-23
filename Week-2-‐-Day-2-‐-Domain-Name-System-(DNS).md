# DNS Fundamentals

## I Must Query You for an Answer

The Domain Name System (DNS), developed by ARPANET in the 1970s, preceded the internet. The original DNS setup consisted of a single file called "hosts" that was stored in an unencrypted format on each computer system.

![I Must Query You for an Answer](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/I%20Must%20Query%20You%20for%20an%20Answer.png)

## What is DNS?

DNS is a naming database in which domain names are translated to IP addresses and vice versa. DNS is like the internet's phonebook, translating human-readable domain names into IP addresses that computers use. It links user queries in web browsers to the desired websites.

## DNS Structure

DNS is a hierarchical structure, with the Root Domain being the highest level. Under the Root Domain are the Top-Level Domains (TLD). The TLD is what comes after the dot in a domain name, such as ".com" in "microsoft.com". Other TLDs include .net, .org, .mil, .gov, and more. Under the TLDs are the Second-Level Domains (SLD). The Second-Level Domain (SLD) is the part of the domain name that is located right before a Top-Level Domain (TLD) such as "microsoft.com".

![DNS Structure](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/DNS%20Structure.png)

## DNS Root Servers

* There are thirteen DNS root serveirs that establish the foundation of the DNS hierarchy.
* These root servers, identified by letters A through M, are distributed globally to enhance redundancy arnd reliability.
* The root servers manage the root zone file, which contains pointers to the authoritative servers for all top-level domains (TLDs) such as .com, .org, and .net.
* When a DNS resolver queries a root server, it responds with the IP address of the authoritative server for the appropriate TLD, redirecting the query to the next level in the DNS hierarchy.

## List of DNS Root Servers

* a.root-servers.net - 198.41.0.4, 2001:503:ba3e::2:30 - Verisign, Inc.
* b.root-servers.net - 199.9.14.201, 2001:500:200::b - University of Southern California, Information Sciences Institute
* c.root-servers.net - 192.33.4.12, 2001:500:2::c - Cogent Communications
* d.root-servers.net - 199.7.91.13, 2001:500:2d::d - University of Maryland
* e.root-servers.net - 192.203.230.10, 2001:500:a8::e - NASA (Ames Research Center)
* f.root-servers.net - 192.5.5.241, 2001:500:2f::f - Internet Systems Consortium, Inc.
* g.root-servers.net - 192.112.36.4, 2001:500:12::d0d - US Department of Defense (NIC)
* h.root-servers.net - 198.97.190.53, 2001:500:1::53 - US Army (Research Lab)
* i.root-servers.net - 192.36.148.17, 2001:7fe::53 - Netnod
* j.root-servers.net - 192.58.128.30, 2001:503:c27::2:30 - Verisign, Inc.
* k.root-servers.net - 193.0.14.129, 2001:7fd::1 - RIPE NCC
* l.root-servers.net - 199.7.83.42, 2001:500:9f::42 - ICANN
* m.root-servers.net - 202.12.27.33, 2001:dc3::35 - WIDE Project

## DNS Recursive and Iterative Queries

Recursive Queries
* In recursive queries, the client asks a DNS resolver for an IP address corresponding to a hostname.
* The DNS resolver is obligated to respond with either the IP address or an NXDOMAIN response.
* The resolver performs all necessary tasks, potentially making iterative queries to other DNS servers to find the answer, and then returns the result to the client.

Iterative Queries (Also known as non-recursive)
* In iterative queries, the client asks a DNS resolver to resolve a hostname.
* The DNS resolver returns either the answer, if available, or a reference to another DNS server that might have the answer.
* The client does not interact directly with upstream DNS servers; the initial DNS resolver handles this.

## Key Differences

* Recursive queries require the DNS resolver to complete all the name resolution work.
* When a DNS resolver perform iterative queries to resolve a domain name, the process involves querying multiple DNS servers to find the definitive answer. The DNS resolver is referred to each DNS server in this process.

![Key Differences](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Key%20Differences.png)

## DNS Caching

* The DNS resolver already has the answer stored in memory (cached).
* It immediately returns the answer to the client without consulting other DNS servers.
* It results in faster internet browsing and reduced strain on network resources.

## Is DNS Secure?

DNS is inherently insecure because it operates both inside and outside company networks, making DNS servers appealing targets for attackers seeking to manipulate responses to clients. Normal DNS communications lack encryption, and DNS resolvers cannot verify response authenticity.

## DNS Threats and Enhancing Security

DNS cache poisoning is a popular threat where attackers manipulate cached data in remote DNS servers, potentially redirecting traffic to malicious IP addresses. To strengthen DNS security, DNSSEC uses digital signatures to verify authoritative zone data, ensuring data integrity during transmission. This safeguards clients from receiving false information or being redirected to harmful sites.

## Conduct a Query

There are two types of lookups that can be done within DNS:
* Forward lookup: Takes a name and translates it to an IP address.
* Reverse lookup: Takes an IP address and translates it to a name.

We can perform our own queries using CMD within our Windows PC.

## Reverse Lookup Example

```
nslookup
```
If you know an IP address, but you do not know the name that is mapped to that IP, you can look it up. The first Server and Address that are shown are the local DNS responder. The second Name and Address are the response to the query nslookup 8.8.8.8. This is called a reverse lookup as we used an IP address to look up a name.

![Reverse Lookup Example](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Reverse%20Lookup%20Example.png)

## Forward Lookup Example

```
nslookup
```
The first two lines are the server and IP of our DNS resolver, while the response to the query is next.

![Forward Lookup Example](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Forward%20Lookup%20Example.png)

## Consider the Real World Scenario

* What type of security issues can you think of that HIM Corp. might encounter in the daily use of DNS?

## Knowledge Check

DNS maps ______ to ______.

<details><summary>Answer</summary>
  <pre>
  IP, Hostname
  </pre>
</details>

## Summary

* DNS is a naming database with a hierarchical structure in which domain names are translated to IP addresses and vice versa.
* DNS root servers are considered authoritative, so they have authority over their zones.
* Recursive DNS queries involve a DNS server handling the entire resolution process to the client.
* Iterative DNS queries involve step-by-step inquiries across servers.
* Iterative DNS queries only receive an answer if the queried server has the required data directly available.
* Since DNS is not inherently secure, we can make our DNS queries and responses more secure by using DNSSEC.
* The forward lookup query takes a name and translates it to an IP address.
* The reverse lookup query takes an IP address and translates it to a name.

# DNS Zones and Records

A DNS zone contains the DNS records that map the Hostnames-to-lP for the domain. The zones within AD are:
* Primary Zone - Considered to be the read-write copy of all of the DNS zone data. All of the zone updates are made to the primary zone and then replicated out to the secondary zones.
* Secondary Zone - Read-only copy of the primary zone and is used to reduce the workload of the primary zone and as a backup.
* Stub Zone - Similar to a secondary zone and only stores the data for the location it is in. It contains the SOA, NS, and A/AAAA records for that location.
* Forward-Lookup Zone - Maps name to IP addresses. The forward lookup zone contains the A, AAAA, CNAME, MX, and other records.
* Reverse-Lookup Zone - Maps IP addresses to names. Only the PTR records are contained within the reverse lookup zone.
* Active Directory Integrated Zone - A primary zone in which the zone file is stored in an Active Directory database instead of on a DNS server. AD automatically updates records when hosts are added to the domain.

## Unveiling the Primary, Secondary, and Stub Zones

DNS zones are like organized folders that help effectively manage and distribute DNS records. Imagine your DNS system as a collection of folders and each folder is a zone. These zones are crucial for keeping everything neat and tidy. Let's explore the three main types of DNS zones:
* Primary
* Secondary
* Stub Zones

## Primary Zone

Primary Zone - The Master Folder
* Think of the primary zone as the original master folder for DNS records.
* It's looked after by special authoritative DNS servers that keep these records up to date.
* When changes need to be made to the records, they are made directly in this primary folder.
* Other folders, called secondary zones, can get their copies from this primary folder, just like copying files.

## Secondary Zone

Secondary Zone - The Copycat Folder
* The secondary zone is like a copycat folder that has the same files as the primary one.
* It doesn't allow changes to the files; it only keeps copies and shares the load.
* If the primary folder gets too busy, the secondary one can help out with the workload.
* If anything happens to the primary folder, the secondary one steps up to keep things running-this is like having a backup.

## Stub Zone

Stub Zone - The Quick Reference List
* Think of the stub zone as a quick reference list of important names in the DNS world.
* It doesn't have all the details, just a list of special names (like favorite contacts in a phone book).
* It's used to streamline the process of finding things and to reduce the traffic generated by asking around for names.
* This list needs to be updated regularly to stay useful and accurate.

Simply put, primary zones act as master folders, secondary zones as backups, and stub zones as quick lists for key names.

## Benefits of Zone Types for Better DNS Management

Choosing the right zone types significantly impacts DNS efficiency, redundancy, and overall performance. By implementing primary, secondary, and stub zones, you can improve availability, offer more reliable DNS resolution, and enhance DNS management practices.

## DNS Records

DNS records are entries that are stored on the DNS server.
* A - DNS host record that stores a hostname and the corresponding IPv4 address.
* AAAA - DNS host record that stores a hostname and the corresponding IPv6 address.
* CNAME - Used as an alias for another hostname.
* MX - Mail exchange record which specifies the SMTP server for outgoing email.
* PTR - Reverse lookup pointer record that resolves an IP address to a domain name.
* SRV - Service location for other communication protocols-similar to MX.
* NS - Provides the address of the authoritative name server.
* SOA -Start of authority record is at the beginning of a DNS zone file and gives the authoritative name server for the current DNS zone.

## Unveiling the Popular DNS Records

Let's explore the vital DNS records (the internet's GPS). These records are like precise directions that tell your computer how to reach the right online 
destination.
* A Record: Guiding You - Think of it as a signpost to websites. When you enter a web address, the A record directs your computer to the exact internet location.
* AAAA Record: Modern Addressing - An updated signpost for 1Pv6 addresses, ensuring your computer reaches the right spot in the latest version.
* CNAME Record: Shortcuts - Offers a nickname or shortcut for websites, simplifying the process of typing web addresses.
* MX Record: Email Guide - Acts like a GPS for emails, directing them to the correct email server.
* PTR Record: Rewinding - Allows you to reverse an IP address into a domain name, handy for verifying email senders.
* SRV Record: Finding Services - Your explorer's map for domain services, helping your computer find chat, VoIP, file sharing, gaming, and web services.
* NS Record: Internet Directors - Like a director guiding your computer, making sure that it reaches the right server.
* SOA Record: Domain Boss - Manages the domain, providing updates, leadership information, and synchronization instructions for other servers.

## Consider the Real World Scenario

* Which types of DNS zones should be in place at HIM Corp? Why?
* What types of DNS records should be added to the zone file? Why?

## Knowledge Check

A forward lookup record:

A. Only contains IP addresses.

B. Maps Hostname to IP address.

C. Only contains Hostnames.

D. Maps IP address to Hostname.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

A primary zone makes all of the read-write changes and syncs to those with secondary zones.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* A DNS zone is comprised of the DNS records responsible for mapping hostnames to IP addresses within a specific domain.
* The zones within Active Directory are Primary, Secondary, Stub, Forward-Lookup, Reverse-Lookup, and Active Directory Integrated.
* DNS records are entries that are stored on the DNS server.
* There are several DNS record types, such as A, AAAA, CNAME, MX, PTR, SRV, NS, and SOA. These records server specific purposes, such as mapping hostnames to IPs, email delivery, authoritative name server info, and more.

# DNS Configuration

## Configure Your DNS Server

Initially, you will want to set up your forward lookup zone. To do this:
1. Begin in Server Manager.
2. Click on Tools in the top right-hand corner.
3. Select DNS from the drop-down menu.

![Configure Your DNS Server](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Configure%20Your%20DNS.png)

4. Navigate to your server name.
5. Expand it by clicking on the ">" sign to reach your domain: SERVER1 > Forward Lookup Zones > cyber.local.

![Configure Your DNS Server](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Configure%20Your%20DNS%202.png)

6. Make sure to click on cyber.local so that it is highlighted.
7. Right-click on cyber.local.
8. Choose New Host (A or AAAA) in the drop-down menu.

![Configure Your DNS Server](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Configure%20Your%20DNS%203.png)

9. Enter test-client in the space for Name and 10.0.0.10 in the space for IP address.
10. Click Add Host.
11. Click OK to close the dialog box.

![Configure Your DNS Server](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Configure%20Your%20DNS%204.png)

![Configure Your DNS Server](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Configure%20Your%20DNS%205.png)

## Viewing the New Record

Notice that we now see the new record in the Forward Lookup Zones folder.

![Viewing the New Record](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Viewing%20the%20New%20Record.png)

No records are seen yet in the Reverse Lookup Zones folder.

![Viewing the New Record](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Viewing%20the%20New%20Record%202.png)

## Reverse Lookup Zone

Now let's configure a PTR record for this host.
1. Right click on Reverse Lookup Zones.
2. Select New Zone.

![Reverse Lookup Zone](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Reverse%20Lookup%20Zone.png)

3. Click Next on the pop-up Wizard.
4. Select Primary zone and store the zone file in Active Directory. Click Next.

![Reverse Lookup Zone](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Reverse%20Lookup%20Zone%202.png)

![Reverse Lookup Zone](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Reverse%20Lookup%20Zone%203.png)

5. Select To all DNS servers running on domain controllers in this domain: cyber.local.
6. Click Next.

![Reverse Lookup Zone](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Reverse%20Lookup%20Zone%204.png)

7. Leave the radio button next to 1Pv4 Reverse Lookup Zone checked.
8. Click Next.

![Reverse Lookup Zone](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Reverse%20Lookup%20Zone%205.png)

9. Enter 10.0.0 for the Network ID.
10. Click Next.

![Reverse Lookup Zone](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Reverse%20Lookup%20Zone%206.png)

11. Select Allow both nonsecure and secure dynamic updates.
12. Click Next.

![Reverse Lookup Zone](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Reverse%20Lookup%20Zone%207.png)

Click Finish.

![Reverse Lookup Zone](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Reverse%20Lookup%20Zone%208.png)

1. Expand Forward Lookup Zones and select cyber.local.
2. Double click on test-client.

![Reverse Lookup Zone](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Reverse%20Lookup%20Zone%209.png)

3. Select Update associated pointer (PTR) record.
4. Click OK.

![Reverse Lookup Zone](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Reverse%20Lookup%20Zone%2010.png)

5. Click on the refresh icon.
6. Expand the Reverse Lookup Zones folder.
7. Click on the 0.0.1 0.in-addr.arpa to view the PTR records.

![Reverse Lookup Zone](https://github.com/Justin-Boyd/MSA/blob/main/Images/Weeks/Week2/Reverse%20Lookup%20Zone%2011.png)

## DNS Troubleshooting Tools

As a Cybersecurity Professional, there are many tools at your disposal. These are a few commonly used tools and their functions:
* nslookup - CMD checks against DNS server configuration.
* dig - Domain Information Groper can identify IP records, verify the query route, and diagnose other DNS issues. It can be downloaded from the website BIND.
* ipconfig /release - Releases current IP address.
* ipconfig /renew - Requests a new IP address from a DHCP server.
* ipconfig /all - Shows all information that is received from the DHCP server.
* ping - Tests connectivity and communication between systems.

## Knowledge Check

What tool would you use to do a reverse lookup?

A. dig

B. nslookup

C. ping

D. ipconfig /all

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

## Summary

* Create forward and reverse lookup zones to achieve comprehensive network mapping for the DNS server.
* Use tools such as nslookup, ping, and ipconfig to troubleshoot DNS issues.