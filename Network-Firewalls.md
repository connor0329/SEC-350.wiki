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


