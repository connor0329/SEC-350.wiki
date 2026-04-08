# Lab

Set up Active Directory on mgmt02, join wks01 to the domain, install Wazuh agents on both Windows machines, and monitor various login events (successful logins, failed logins, RDP connections) through Wazuh.


## Install Active Directory Domain Services on mgmt02

Server Manager → Manage → Add Roles and Features   
* Select "Active Directory Domain Services"

### Active Directory Installation Steps

#### 1. Add Roles and Features Wizard:

Before You Begin: Click Next
Installation Type:

* Select Role-based or feature-based installation
* Click Next


Server Selection:

* Select Select a server from the server pool
* Choose your mgmt02 server (should be the only one listed)
* Click Next


Server Roles:

* Check Active Directory Domain Services
* Pop-up will ask to add features - click Add Features
* Click Next


Features:

* Leave defaults (DNS Server will be added automatically later)
* Click Next


AD DS:

* Click Next (just informational)


Confirmation:

* Click Install
* Wait for installation to complete
* Don't close yet - click Promote this server to a domain controller

#### 2. Active Directory Configuration Wizard:

Deployment Configuration:

* Select Add a new forest
* Root domain name: connor.local (or yourlastname.local)
* Click Next


Domain Controller Options:

* Forest functional level: Windows Server 2016 (or highest available)
* Domain functional level: Windows Server 2016 (or highest available)
* Check Domain Name System (DNS) server
* Check Global Catalog (GC)
* DSRM Password: Enter a strong password (save it!)
* Click Next


DNS Options:

* Warning about delegation - ignore it, click Next


Additional Options:

* NetBIOS name will auto-populate (CONNOR)
* Click Next


Paths:

* Leave defaults (C:\Windows\NTDS, etc.)
* Click Next


Review Options:

* Review settings
* Click Next


Prerequisites Check:

* Wait for checks to complete
* Warnings are normal - click Install


Installation: 

* Server will automatically restart when done

## Open firewall ports on fw-mgmt for domain join

Active Directory isn't a single service, it's a collection of multiple services working together (Kerberos for authentication, LDAP for directory queries, DNS for name resolution, SMB for file sharing/group policy, RPC for remote management, etc.), and each service requires its own specific port to communicate between the domain controller and client machines. When wks01 joins the domain, it needs to talk to mgmt02 using all these different services simultaneously, so all the corresponding ports must be open or the domain join will fail at whichever service can't connect.

### TCP Ports

```bash
set firewall group port-group AD_TCP port 53
set firewall group port-group AD_TCP port 88
set firewall group port-group AD_TCP port 135
set firewall group port-group AD_TCP port 139
set firewall group port-group AD_TCP port 389
set firewall group port-group AD_TCP port 445
set firewall group port-group AD_TCP port 464
set firewall group port-group AD_TCP port 636
set firewall group port-group AD_TCP port 3268
set firewall group port-group AD_TCP port 3269
set firewall group port-group AD_TCP port 49152-65535
```

### UDP Ports

```bash
set firewall group port-group AD_UDP port 53
set firewall group port-group AD_UDP port 88
set firewall group port-group AD_UDP port 123
set firewall group port-group AD_UDP port 389
set firewall group port-group AD_UDP port 464
```

## Apply AD port groups to LAN-to-MGMT firewall rules

### AD TCP from LAN to mgmt02

```bash
set firewall ipv4 name LAN-to-MGMT rule 40 action accept
set firewall ipv4 name LAN-to-MGMT rule 40 source address 172.16.150.100-172.16.150.150
set firewall ipv4 name LAN-to-MGMT rule 40 destination address 172.16.200.11
set firewall ipv4 name LAN-to-MGMT rule 40 destination group port-group AD_TCP
set firewall ipv4 name LAN-to-MGMT rule 40 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 40 description "Allow AD TCP from LAN to mgmt02"
```

wks01 is getting a DHCP lease somewhere in the IP range: 172.16.150.100-172.16.150.150 configured from [[Practical Assesment]]

### AD UDP from LAN to mgmt02

```bash
set firewall ipv4 name LAN-to-MGMT rule 41 action accept
set firewall ipv4 name LAN-to-MGMT rule 41 source address 172.16.150.100-172.16.150.150
set firewall ipv4 name LAN-to-MGMT rule 41 destination address 172.16.200.11
set firewall ipv4 name LAN-to-MGMT rule 41 destination group port-group AD_UDP
set firewall ipv4 name LAN-to-MGMT rule 41 protocol udp
set firewall ipv4 name LAN-to-MGMT rule 41 description "Allow AD UDP from LAN to mgmt02"
```

## Change DNS and join Domain on wks01

1. Set DNS to mgmt02's IP: 172.16.200.11
2. Windows+R → sysdm.cpl → Computer Name → Change
3. Join domain: connor.local
4. Enter domain admin credentials
5. Restart

