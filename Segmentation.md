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

## Create a source rule 30 for NAT FROM MGMT to WAN

We're adding a new management network (172.16.200.0/28) that sits behind fw-mgmt, which connects to fw01's LAN interface. NAT rule 30 is needed so that MGMT network traffic can reach the internet

### NAT 

```bash
configure 
set nat source rule 30 description "NAT FROM MGMT to WAN"
set nat source rule 30 outbound-interface name 'eth0'
set nat source rule 30 source address 172.16.200.0/28 
set nat source rule 30 translation address masquerade
commit 
save
```
<img width="614" height="307" alt="image" src="https://github.com/user-attachments/assets/7973e49b-8496-4440-b23b-591b7bd6b049" />

### DNS Forwarding 

```bash
configure
set service dns forwarding listen-address 172.16.200.2 
set service dns forwarding allow-from 172.16.200.0/28 
commit 
save
```
<img width="673" height="208" alt="image" src="https://github.com/user-attachments/assets/81aa1ed3-b9d3-41bb-be7a-d3321efefd75" />

## Configure fw-mgmt

In the previous weeks, we only had the `mgmt01` box on the LAN. Now we are adding the Management Firewall to separate the main LAN production network from the systems used by administrators to manage this network (MGMT). This is useful because if an attacker compromises a regular workstation on the LAN, the management firewall prevents them from directly accessing the administrative tools and servers that control the entire network.

### Add the LAN and MGMT interface 

<img width="412" height="155" alt="image" src="https://github.com/user-attachments/assets/a9d7168b-fc4c-4746-b96e-31d1598fb00e" />

<img width="433" height="150" alt="image" src="https://github.com/user-attachments/assets/5d080229-526e-4610-af18-acc4b1b9ae25" />

### Hostname 
```bash
configure
set system host-name fw-mgmt-connor
commit 
save
exit
```

### Set a Description and IP Address for each Interface (eth0, eth1)

> [!NOTE]
Note that the MGMT’s SEC350-LAN Interface is on 172.16.150.3 (.2 is already used by FW01’s LAN interface)


```bash
configure
set interfaces ethernet eth0 description SEC350-LAN
set interfaces ethernet eth1 description SEC350-MGMT
set interfaces ethernet eth0 address 172.16.150.3/24
set interfaces ethernet eth1 address 172.16.200.2/28
commit 
save
```

<img width="1168" height="309" alt="image" src="https://github.com/user-attachments/assets/d779e5ac-8798-432b-9a29-5766b35f9faf" />


### Gateway and DNS 

Set the following:

* gateway next-hop (static route)
* name server to your FW01’s LAN interface address 
* set dns forwarding such that requests are allowed from your management subnet and management interface


```bash
configure 

set protocols static route 0.0.0.0/0 next-hop 172.16.150.2 

set system name-server 172.16.150.2

set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
set service dns forwarding system

commit
save
```

## Configure mgmt02

mgmt02 is a Windows server on the management segment, and uses the management segment’s interface for GW and DNS

### Make sure its on MGMT

<img width="445" height="160" alt="image" src="https://github.com/user-attachments/assets/5a35ba9b-a727-4b0a-a022-7d971a1a3033" />

### Named User and Hostname

Refer to [wks01-setup](#wks01-config)

### Network Config 

* IP Address: 172.16.200.11
* Subnet Mask: 255.255.255.240
* Gateway: 172.16.200.2
* DNS: 172.16.200.2

##  RIP on FW01 and FW-MGMT

> [!NOTE]
Rather than double NAT from MGMT to LAN and LAN to WAN we will implement RIP which will greatly simplify the routing from MGMT to LAN.  It will also increase our visibility for sensors outside of the MGMT network.

RIP (Routing Information Protocol) is a way for routers to automatically tell each other what networks they're connected to, so they can build routing tables without you manually configuring every route

**We are going to configure fw01 and fw-mgmt in such a way that they know of each other's attached networks**

### fw01

Enable RIP on eth2(LAN) and advertise the DMZ Network

```bash
configure
set protocols rip interface eth2
set protocols rip network 172.16.50.0/29
commit
save 
```
<img width="537" height="126" alt="image" src="https://github.com/user-attachments/assets/6742036b-7406-41e4-a962-ee35a903b33a" />

### fw-mgmt

```bash
configure
set protocols rip interface eth0
set protocols rip network 172.16.200.0/28
commit
save 
```
<img width="577" height="128" alt="image" src="https://github.com/user-attachments/assets/1ed4ed96-1468-4098-9dcf-70de5c008d5d" />


## Wazuh Box Config

Wazuh is a security monitoring platform that collects logs and security events from systems across your network, analyzes them for threats or suspicious activity, and presents everything in a dashboard. It's replacing the old log server but adds threat detection and security analysis on top of basic log collection.

[Wazuh Documentation](https://documentation.wazuh.com/current/getting-started/index.html)

**Wazuh is being ran on an ubuntu box so some configs may be different from typical**

### Make sure its on the MGMT interface

<img width="440" height="160" alt="image" src="https://github.com/user-attachments/assets/a2d450ec-3621-44b1-b1e3-5077a413b4e8" />


### Hostname 

```bash
sudo hostnamectl set-hostname wazuh-connor
```

### Sudo User

```bash
sudo adduser connor
sudo passwd connor
sudo usermod -aG sudo connor
```


### Network Config 

Netplan is Ubuntu's network configuration tool that uses YAML files (like `/etc/netplan/50-cloud-init.yaml`) to set up network interfaces, IP addresses, gateways, and DNS settings

[Netplan Documentation](https://netplan.readthedocs.io/en/stable/howto/)

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

<img width="572" height="272" alt="image" src="https://github.com/user-attachments/assets/b7f3db16-3a30-4f8c-a8a3-19a572f8d42d" />

```bash
sudo netplan apply
```

## Update Client Logging Configs

> [!NOTE]
fw01 and web01 have stale syslog configurations because log01 is decommissioned.  Remove those log forwarding messages from the Vyos syslog configuration and the web01 client configuration.  In the near future, Wazuh agents will forward specific messages (instead of all of them).

### On web01, remove your rsyslog dropin configuration from /etc/rsyslog.d

```bash
cd /etc/rsyslog.d
rm -f sec350.conf
```

### On fw1, delete syslog host 172.16.50.5 setting from configuration

```bash
configure
delete system syslog remote 172.16.50.5
commit
save
```


