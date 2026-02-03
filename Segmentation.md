# Lab

This lab expands the network architecture by adding a dedicated management segment and a second firewall to separate administrative systems from production networks.  A new management network gets created with its own firewall acting as a gateway between the LAN and management zones. A Windows workstation joins the LAN to represent typical user systems, while a Windows server and the new Wazuh security monitoring platform get deployed on the isolated management segment. The two firewalls implement RIP routing protocol so they can share route information about their connected networks, eliminating the need for double NAT and simplifying traffic flow from management through LAN to WAN. The old log server gets retired as Wazuh takes over the security monitoring role from the management network. Firewall rules and NAT configurations get updated to allow proper traffic between the new segments while maintaining security boundaries. By the end, administrators can reach systems across all network zones from the management segment, RIP automatically propagates routing information between firewalls, and the foundation is in place for centralized security monitoring through Wazuh without exposing management tools to less trusted networks.

## wks01 Config 

### Make sure its on the LAN

<img width="414" height="160" alt="image" src="https://github.com/user-attachments/assets/352a7125-34bd-41b3-8a22-f3e160a7429f" />

### Create a named user and add them to the Administrator's Group 

* Windows + r
   * Type lusrmgr.msc
* Users > New User (right clik) > Fill out Details > Password Never Expires
* Right click user > Properties > Member of > Add > Administrators

### Hostname 

* Right click Windows > System > Rename this PC > wks01-connor > Restart

### Network Config 

* Control Panel > Network and Internet > Network and Sharing Center > Ethernet > Properties > IPv4 > Properties 
   * IP Address: 172.16.150.50
   * Subnet Mask: 255.255.255.0
   * Gateway: 172.16.150.2
   * DNS: 172.16.150.2

