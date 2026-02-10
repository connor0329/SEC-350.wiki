# Lab

This lab implements proper firewall rules on both fw01 and fw-mgmt to control traffic between all network zones. Instead of allowing everything by default, the firewalls are configured to drop all traffic unless explicitly permitted, then specific rules get added to allow only necessary connections like HTTP to the web server, Wazuh agent communication on ports 1514/1515, and SSH for management. The lab teaches how to read firewall logs to figure out why connections are failing, then write rules to allow legitimate traffic while blocking everything else. Each firewall rule specifies exactly which source can talk to which destination on which ports, with separate rules needed for traffic going in one direction versus coming back the other way. By the end, fw01 controls traffic between WAN/DMZ/LAN zones and fw-mgmt controls traffic between LAN/MGMT zones, creating multiple layers of filtering that prevent unauthorized access while allowing administrators and services to function properly.

## Configuring fw01

### Create a link firewall zones to interfaces (eth0, eth1, eth2)

Firewall zones are groups that you assign to network interfaces (like WAN zone on eth0, DMZ zone on eth1, LAN zone on eth2), which lets you apply different security rules based on where traffic is coming from and where it's going. We're using zones to create specific firewall rules between each pair of networks (like WAN-to-DMZ, LAN-to-MGMT) so traffic from less trusted zones gets heavily restricted while traffic from trusted zones gets more access.