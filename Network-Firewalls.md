# Lab

This lab implements proper firewall rules on both fw01 and fw-mgmt to control traffic between all network zones. Instead of allowing everything by default, the firewalls are configured to drop all traffic unless explicitly permitted, then specific rules get added to allow only necessary connections like HTTP to the web server, Wazuh agent communication on ports 1514/1515, and SSH for management. The lab teaches how to read firewall logs to figure out why connections are failing, then write rules to allow legitimate traffic while blocking everything else. Each firewall rule specifies exactly which source can talk to which destination on which ports, with separate rules needed for traffic going in one direction versus coming back the other way. By the end, fw01 controls traffic between WAN/DMZ/LAN zones and fw-mgmt controls traffic between LAN/MGMT zones, creating multiple layers of filtering that prevent unauthorized access while allowing administrators and services to function properly.

## Configuring fw01

### Create and link firewall zones to interfaces (eth0, eth1, eth2)

Firewall zones are groups that you assign to network interfaces (like WAN zone on eth0, DMZ zone on eth1, LAN zone on eth2), which lets you apply different security rules based on where traffic is coming from and where it's going. 

```bash
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN
set firewall zone WAN member interface eth0
set firewall zone DMZ member interface eth1
set firewall zone LAN member interface eth2
commit save
```

### Create default drop and log rules (Firewalls)

Default drop rules block all traffic between zones unless you've specifically created a rule to allow it, and default log rules write a message to the log file every time traffic gets blocked so you can see what's being denied and troubleshoot connection issues.

```bash
set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-WAN default-action drop
set firewall ipv4 name WAN-to-DMZ default-log 
set firewall ipv4 name DMZ-to-WAN default-log
commit save
```

### Assigning the Firewalls (drop and log rules) to the Zones

```bash
set firewall zone WAN from DMZ firewall name DMZ-to-WAN 
set firewall zone DMZ from WAN firewall name WAN-to-DMZ 
commit
save
```

## Attempt to Connect to web01 via rw01 with these new firewall rules 

<img width="350" height="68" alt="image" src="https://github.com/user-attachments/assets/7bbd2ca4-6f20-4662-9a70-e3f24b872076" />

Should fail with these new rules

### Tail the firewall logs on fw01 to evaluate the failed connection

<img width="1108" height="122" alt="image" src="https://github.com/user-attachments/assets/9a4b89f3-be48-4ff3-bf4a-3085ba9cd8a3" />

There is lots of good troubleshooting data here! This screenshot indicates:
* That the default drop rule for WAN-TO-DMZ via eth0 was invoked
* The source ip is rw01 (10.0.17.18)
* The destination ip is web01 (172.16.50.3)
* The protocol is ICMP 

## Allow HTTP Inbound on fw01

Allow http traffic from the WAN to the DMZ based web01 (172.16.50.3)

```bash
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to DMZ"
set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp 
commit save
```

### Try to connect via http on rw01 to web01

<img width="330" height="51" alt="image" src="https://github.com/user-attachments/assets/ba24737c-8dff-439e-aa13-be6934a689ab" />   
 

This time the failure is due to another firewall.  The communication was stopped on the way back out, not on the way in.  We need to explicitly tell the **DMZ-TO-WAN firewall to allow established connections initiated from the WAN back out again**


### Allow connections initiated from the WAN back out 

```bash
set firewall ipv4 name DMZ-to-WAN rule 1 action accept 
set firewall ipv4 name DMZ-to-WAN rule 1 description "DMZ back out to WAN"
set firewall ipv4 name DMZ-to-WAN rule 1 state established
commit save
```

## DMZ and LAN Traffic Firewalls

We are going to continue our firewalling by creating default firewalls for LAN and DMZ and link them to zone policies

### Create default drop and log rules (Firewalls)

```bash
set firewall ipv4 name DMZ-to-LAN default-action drop
set firewall ipv4 name LAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-LAN default-log 
set firewall ipv4 name LAN-to-DMZ default-log
commit save
```

### Assigning the Firewalls (drop and log rules) to the Zones

```bash
set firewall zone LAN from DMZ firewall name DMZ-to-LAN 
set firewall zone DMZ from LAN firewall name LAN-to-DMZ 
commit save
```

## Allow Wazuh Agent Communication

Right now we have firewalls whose only rules are to drop everything (except port 80 to web01 from the WAN).The Wazuh server expects clients to connect to it via tcp/1514 and tcp/1515. We need to make sure the Wazuh agent (on web01 in the DMZ) can communicate with the Wazuh Server (in the LAN) 

### Allow port 1514, and 1515 traffic from the DMZ to LAN

```bash
set firewall ipv4 name DMZ-to-LAN rule 10 action accept
set firewall ipv4 name DMZ-to-LAN rule 10 description "Allow Wazuh agent to Server"
set firewall ipv4 name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514,1515
set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp 
commit save
```

### Allow established Wazuh traffic back

```bash
set firewall ipv4 name LAN-to-DMZ rule 1 action accept 
set firewall ipv4 name LAN-to-DMZ rule 1 description "LAN back out to DMZ"
set firewall ipv4 name LAN-to-DMZ rule 1 state established
commit save
```

## Configure LAN-TO-WAN and WAN-to-LAN Firewalls

Create a default LAN to WAN firewall and associate it with the appropriate zone policy.  This firewall will have only one rule allowing LAN clients to initiate WAN connections.

### LAN-to-WAN

#### Create default drop and log rules (Firewalls)

```bash
set firewall ipv4 name LAN-to-WAN default-action drop
set firewall ipv4 name LAN-to-WAN default-log 
commit save
```

#### Assigning the Firewalls (drop and log rules) to the Zones

```bash
set firewall zone WAN from LAN firewall name LAN-to-WAN
commit save 
```

#### Assign just a Rule 1 with the action "accept"

```bash
set firewall ipv4 name LAN-to-WAN rule 1 action accept
commit save
```

### WAN-to-LAN

#### Create default drop and log rules (Firewalls)

```bash
set firewall ipv4 name WAN-to-LAN default-action drop
set firewall ipv4 name WAN-to-LAN default-log 
commit save
```

#### Assigning the Firewalls (drop and log rules) to the Zones

```bash
set firewall zone LAN from WAN firewall name WAN-to-LAN
commit save
```

#### Allow established WAN traffic back

```bash
set firewall ipv4 name WAN-to-LAN rule 1 action accept
set firewall ipv4 name WAN-to-LAN rule 1 Description "WAN back to LAN"
set firewall ipv4 name WAN-to-LAN rule 1 state established
commit save
```

## Configure LAN to DMZ Firewall

Create firewall rules on LAN-TO-DMZ that allow 

* Port 80/tcp from LAN to web01 (172.16.50.3)
* Port 22/tcp from mgmt01 (172.16.150.10) to the DMZ


### Firewall rule that allows Port 80/tcp from LAN to web01

```bash
set firewall ipv4 name LAN-to-DMZ rule 10 action accept 
set firewall ipv4 name LAN-to-DMZ rule 10 description "Allow HTTP from LAN to web01"
set firewall ipv4 name LAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name LAN-to-DMZ rule 10 destination port 80
set firewall ipv4 name LAN-to-DMZ rule 10 protocol tcp
commit save
```

### Firewall rule that allows Port 22/tcp from mgmt01 to DMZ 

```bash
set firewall ipv4 name LAN-to-DMZ rule 20 action accept 
set firewall ipv4 name LAN-to-DMZ rule 20 description "Allow SSH from mgmt01 to DMZ"
set firewall ipv4 name LAN-to-DMZ rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-DMZ rule 20 destination address 172.16.50.0/29
set firewall ipv4 name LAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp
commit save
```

### Allow established connection back 

```bash
set firewall ipv4 name DMZ-to-LAN rule 1 action accept 
set firewall ipv4 name DMZ-to-LAN rule 1 description "DMZ back out to LAN"
set firewall ipv4 name DMZ-to-LAN rule 1 state established
commit save
```

## Configure fw-mgmt

### Create and link firewall zones to interfaces (eth0, eth1) 

```bash
set firewall zone LAN
set firewall zone MGMT
set firewall zone LAN member interface eth0
set firewall zone MGMT member interface eth1
commit save
```

### Create default drop and log rules (Firewalls)

```bash
set firewall ipv4 name LAN-to-MGMT default-action drop
set firewall ipv4 name MGMT-to-LAN default-action drop
set firewall ipv4 name LAN-to-MGMT default-log
set firewall ipv4 name MGMT-to-LAN default-log
commit save
```

### Assigning the Firewalls (drop and log rules) to the Zones

```bash
set firewall zone MGMT from LAN firewall name LAN-to-MGMT
set firewall zone LAN from MGMT firewall name MGMT-to-LAN
commit save
```

## LAN to MGMT

Create a LAN-to-MGMT firewall that:

* Allows 1514,1515/tcp from LAN to wazuh
* Allows 443/tcp from mgmt01 on LAN to wazuh
* Allows 22/tcp from mgmt01 on LAN to wazuh
* Allows established traffic back through the related firewall

### Firewall rule that allows ports 1514,1515 

```bash
set firewall ipv4 name LAN-to-MGMT rule 10 action accept 
set firewall ipv4 name LAN-to-MGMT rule 10 description "Agent from LAN to Wazuh"
set firewall ipv4 name LAN-to-MGMT rule 10 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 10 destination port 1514,1515
set firewall ipv4 name LAN-to-MGMT rule 10 protocol tcp
```

### Firewall rule that allows ports 443 (HTTPS), 22 (SSH) from mgmt01 on LAN to wazuh

```bash
set firewall ipv4 name LAN-to-MGMT rule 20 action accept 
set firewall ipv4 name LAN-to-MGMT rule 20 description "HTTPS and SSH from mgmt01 to wazuh"
set firewall ipv4 name LAN-to-MGMT rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-MGMT rule 20 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 20 destination port 443,22
set firewall ipv4 name LAN-to-MGMT rule 20 protocol tcp
```

### Allow established connection back 

```bash
set firewall ipv4 name LAN-to-MGMT rule 1 action accept
set firewall ipv4 name LAN-to-MGMT rule 1 description "LAN back to MGMT"
set firewall ipv4 name LAN-to-MGMT rule 1 state established
```

## MGMT to LAN

Create a MGMT-TO-LAN firewall that:

* Allows MGMT to initiate any connection to the LAN
* Allows MGMT to initiate any connection to the DMZ
* Allows established traffic back again

### Firewall rule that allows MGMT to initiate any connection to the LAN

```bash
set firewall ipv4 name MGMT-to-LAN rule 10 action accept 
set firewall ipv4 name MGMT-to-LAN rule 10 description "MGMT to LAN"
set firewall ipv4 name MGMT-to-LAN rule 10 destination address 172.16.150.0/24 
```

### Firewall rule that allows MGMT to initiate any connection to the DMZ

```bash
set firewall ipv4 name MGMT-to-LAN rule 20 action accept 
set firewall ipv4 name MGMT-to-LAN rule 20 description "MGMT to DMZ"
set firewall ipv4 name MGMT-to-LAN rule 20 destination address 172.16.50.0/29
```

### Firewall rule that allows established traffic back again

```bash
set firewall ipv4 name MGMT-to-LAN rule 1 action accept 
set firewall ipv4 name MGMT-to-LAN rule 1 description "MGMT back out to LAN"
set firewall ipv4 name MGMT-to-LAN rule 1 state established
```


