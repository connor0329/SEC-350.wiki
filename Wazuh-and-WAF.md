# Lab

This lab adds ModSecurity to the web server to protect it from malicious web requests. Since web01 currently can't reach the internet due to firewall restrictions, the first step involves temporarily opening fw01's DMZ-to-WAN firewall rules so the server can download and install ModSecurity, its ruleset, and PHP. Once installed, the temporary rule gets removed to lock things down again. The testing phase involves uploading a PHP webshell to the website and using it to run commands remotely on the server, demonstrating how an attacker could compromise a web application. ModSecurity watches HTTP requests and blocks ones that look dangerous, like trying to read password files or execute system commands. When ModSecurity blocks something, it writes to Apache's error log, and the Wazuh agent picks up these events and sends them to the Wazuh dashboard where you can see exactly what attacks were attempted and stopped. This shows how a web application firewall acts as an additional layer of protection beyond the network firewall, specifically watching for attacks that come through normal web traffic on port 80.

## WAN to DMZ

web01's ability to talk to the WAN and the WANs ability to talk to web01 might be currently restricted.  Updating and patching the server is one of the things we must do from time to time. We need to add a new permanent rule to Vyos such that established connections from the DMZ-to-WAN are allowed back through the WAN-to-DMZ firewall

```bash
set firewall ipv4 name WAN-to-DMZ rule 1 action accept 
set firewall ipv4 name WAN-to-DMZ rule 1 description "WAN back out to DMZ"
set firewall ipv4 name WAN-to-DMZ rule 1 state established
commit save
```

## DMZ to WAN

web01 needs to download software from the internet, but the DMZ-to-WAN firewall is currently blocking it, so rule 999 temporarily allows web01 to connect to the WAN for updates, then you delete it afterward to lock things back down.

```bash
set firewall ipv4 name DMZ-to-WAN rule 999 action accept 
set firewall ipv4 name DMZ-to-WAN rule 999 source address 172.16.50.3
```

