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

