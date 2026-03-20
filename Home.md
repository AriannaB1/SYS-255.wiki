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

## 1/29/2026 Lab 03:
In this lab, I set up and configured a Rocky Linux server. I configured the systems network settings, including its IP address, gateway, DNS, and hostname, and created a named user with admin privileges. I tested connectivity by pinging google.com and my fw01 and ad01 machines, added DNS records so the server could be reached by hostname, and verified remote access using SSH from my wks01 machine. I used commands during the SSH session such as ls -la, history | head -n 10, and cat .bash_history. The command ls -la allowed me to see all the files and directories in the current folder in long format, so I could see permissions and hidden files. The command history | head -n 10 allowed me to see the 10 most recent commands I had run. Lastly, cat .bash_history also allowed me to see my previously ran commands. 

### Commands Used
* ls -la ~
* ls .bash_history
* cat .bash_history
* history | head -n 10
* ssh (linux username)
* useradd (username)
* passwd (password of choice)
* usermod -aG wheel (username)

### Other Linux Commands
* uname - allows you to get basic information about the OS
* df - displays disk filesystem information
* alias - creates custom shortcuts for commands

## 2/8/2026 Lab 04:
I looked into the IP Address Lease Time part of one of the DHCP packets. This shows the amount of time a device is allowed to use an IP address that a DHCP server assigns to it. This exists so that DHCP servers do not run out of IP addresses, it allows them to reuse them. I saw the IP address release time in the ACK DHCP packet on Wireshark, and I saw it was 11 hours, 40 minutes, 41 seconds. 

Another thing I looked into was the Domain Server Name section, which was also under the ACK packet. This tells the client where to send DNS queries. Without this, the client would not be able to access websites or other services by name because it translates the names into IP addresses.

Lastly, I looked into the Transaction ID of a DHCP packet. This is something that is part of every packet, and it helps identify what DHCP packets are from the same exchange. It allows the client and server to match the right responses to the right request. You can see it in the packets that Wireshark captures on the right side.

## Linux File Permissions:
This command creates groups.
* groupadd (name of group)

This command adds users to a group.
*usermod -aG (name of group) (username)

This command adds write permissions to a group.
* chmod g+w (filename)

This command removes others access to a file.
* chmod o-rwx (filename)

Files and directories have permissions for the owner, the group, and others. These permission are represented by r for read, w for write, and x for execute. Chown is the command that allows you to change who owns a file. The command ls -l (directory) lists details about files in a directory, so it shows the permissions, the file type, the owner, and the group for a file. The command ls -ld (directory) shows similar results except they are for the directory, rather than the files. 

## Securing SSH:
To make sure you could not SSH to the root user, I used vi to edit the sshd_config file. I then found the PermitRootLogin section and changed it to no. Then I restarted the ssh service to make sure the changes were added.

The /var/log/btmp file records failed login attempts. It is a binary file that cannot be read without using last in the command. It displays who tried to log in, when, and from what host. The journalctl -u sshd command queries the systemd journal for the SSH service and shows all of the SSH related events. /var/log/btmp focuses on login failures, while journalctl -u sshd shows ssh activity. 

# Server Core and Remote Administrator Tools
### How to Create a Group Policy to Map a Drive to a Share
1. Open Server Manager > Tools > Group Policy Management
2. Expand the domain in the left pane > right click Group Policy Objects > New
3.Give it a name and click OK
4. Right click the new GPO > Edit
5. Go to User Configuration > Preferences > Windows Settings > Drive Maps
6. Right click in the right pane > New > Mapped Drive
7. Configure it:
* Action: Create
* Location: Location of share
* Label as: optional but it gives it a name
* Drive Letter: choose letter 
* Check Reconnect
* Under Hide/Show this drive: choose Show this drive
8. In the same Drive Map Properties window, click the Common Tab
9. Check the Item-level targeting > click Targeting
10. Click New Item > Security Group
11. Click the ... button and browse to the group you want to add, add it and click OK
12. Make sure to check the Run in logged-on user's security context box
13. Click apply > OK to save the drive map
14. Back in Group Policy Management, find the OU that contains the users from the group you added to the GPO
15. Right click that OU > Link an Existing GPO
16. Select the drive map you created > OK
17. Then test it by running gpupdate /force and then gpresult /r

You should then see the new map under Applied Group Policy Objects and under this PC in the file explorer. 

# Apache Lab
## Linux Domain Join
1. I had to run this command to install the packages that allow me to join the machine to an AD domain. 

`sudo dnf install realmd sssd oddjob oddjob-mkhomedir samba-common-tools adcli krb5-workstation`

What this command does:
* **realmd** - the main tool for discovering and joining AD domains
* **sssd** - System Security Services Daemon, it handles authentication and caching of user/group info from AD, its what allows AD user to log in after the domain join
* **oddjob** - a D-Bus service that runs privileged tasks on behalf of other processes, required for things like home directory creation at login
* **oddjob-mkhomedir** - a plugin for oddjob that automatically creates a home directory the first time an AD user logs in
* **samba-common-tools** - provides Samba utilities like net that are used for AD communication and machine account management 
* **adcli** - a low level tool for performing AD operations directly against AD's LDAP/Kerberos interfaces
* **krb5-workstation** - Kerberos 5 client tools used for obtaining and managing Kerberos tickets, which is the authentication protocol AD uses

2. I then ran this command to join the domain.

`sudo realm join --user=arianna.belliveau-adm@ARIANNA.LOCAL ARIANNA.LOCAL`

## Apache Installation and Firewall-cmd Configuration
1. I ran this command to install the httpd daemon.

`sudo dnf install httpd`

2. Then I ran this command to enable the http service.

`sudo systemctl enable httpd`

3. I then ran this to start the http service.

`sudo systemctl start httpd`

4. I then had to add ports 80/tcp and 443/tcp as defined services to my firewall permanently. 

`sudo firewall-cmd --permanent --zone=public --add-port-80/tcp`

`sudo firewall-cmd --permanent --zone=public --add-port-443/tcp`

5. Then I had to reload the firewall-cmd.

`sudo firewall-cmd --reload`

6. I checked the ports to make sure they were added.

`sudo firewall-cmd --list-services --permanent`

7. I listed the firewall configurations.

`firewall-cmd --list-all`

# How to configure the Windows DHCP Server
1. Open DHCP Manager by going to Server Manager -> Tools -> DHCP
2. Expand the DHCP server -> right click on IPv4 -> click New Scope
3. Name the scope, then set the IP address pool range that DHCP will use to give IP addresses
4. Keep the standard lease duration
5. Add the Gateway IP address
6. Add the DNS server
7. Add the Domain Name: (name).local
8. Click Yes, activate this scope now
9. Restart the DHCP service
10. Go to the workstation that needs the new IP and in the cmd run ipconfig /release then ipconfig /renew 
11. Then run ipconfig to check to see if there is a new IP from the scope