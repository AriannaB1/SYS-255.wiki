Welcome to my SYS-255 tech journal!

## 1/21/2026 Lab 01:
In this lab I set up a virtual network with a pfSense firewall and a Windows workstation. I set up the firewall with separate LAN and WAN interfaces, gave each one a static IP, and made sure it could route traffic between the LAN and the internet. Then I connected the Windows workstation to the LAN and set its network settings so it could talk to the firewall. After that, I used the pfSense web interface to change some settings, like WAN security and DNS. I tested the setup by pinging from both the firewall and the workstation, searching up champlain.edu, and running the tracert command to see how traffic moved from the LAN to the internet. 

### Commands Used:
* tracert -h 3 google.com
* ipconfig
* hostname
* ping -h 1 champlain.edu
* ping -n 1 google.com
* whoami

### Topics to Research:
1. what does "block private network from entering via WAN" do in pfsense?
2. DHCP for WAN IPV4 address
3. DNS 8.8.8.8 

# Module 2: DNS and Active Directory Domain Services

### AD - Core Services
* Active Directory Domain Services (AD DS)
* DNS (if dns is not available, Microsoft will install it during the AD setup Wizard)
* DHCP

### DNS - Record Types

A - address record used to resolve a name to an IPv4 address (the most common record)

CNAME - canonical name record used to alias one name to another

AAAA - address record used to resolve a name to an IPv6

PTR - pointer record used to resolve IPv4 address to a name (inverse query)

MX - mail exchange used to identify the email servers for a domain

SRV - service locator used to locate services such as SIP servers, conference servers or other services

## 1/25/2026 Lab 02:
In this lab, I set up a Windows Server 2019 VM to act as a domain controller by installing Active Directory Domain Services (ADDS) and DNS. I gave the server a static IP, proper network settings, and a hostname, then promoted it to a new domain and forest. After that, I added DNS records so computers on the network could find each other by name, and I created a domain admin account and a regular user account. Then I set WKS01 to use the server for DNS, joined it to the domain, and confirmed everything was working by logging in with a domain account and running commands to test name resolution. 

### Commands used
* nslookup 10.0.5.2
* nslookup fw01-arianna
* nslookup arianna.local
* whoami
* hostname
