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

## Adding modsecurity and php to web01

ModSecurity protects the web server by blocking malicious HTTP requests that come through normal web traffic on port 80, which the network firewall allows through. PHP is needed to run the webshell that demonstrates how attackers can execute commands on the server, which ModSecurity then detects and blocks.

### modsecurity Install

```bash
sudo dnf install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y
sudo systemctl restart httpd
```

### Delete the temporary 999 rule on fw01

```bash
delete firewall ipv4 name DMZ-to-WAN rule 999
commit save
```

### Create a simple php webshell

```bash
cd /var/www/html
nano shell.php
```

<img width="270" height="114" alt="image" src="https://github.com/user-attachments/assets/c8e4f81a-2917-450b-b8e9-d679abc1851d" />

`<?php ?>` - Tells the web server this is PHP code that needs to be executed   
`isset($_GET['cmd'])` - Checks if someone actually provided a cmd parameter in the URL      
`$_GET['cmd']` - Grabs whatever comes after ?cmd= in the URL (like ?cmd=whoami)       
`system()` - Runs whatever command was passed as if you typed it directly in the terminal on the server

###  Use the php webshell to execute a command like ifconfig on rw01

<img width="526" height="135" alt="image" src="https://github.com/user-attachments/assets/f7616afc-4c57-464a-97bf-263c472115f9" />

**Example flow:**

User visits: `http://172.16.50.3/shell.php?cmd=whoami`   
PHP sees `cmd=whoami`   
Runs `system('whoami')` on the server   
Returns the output to the browser


### Use the php webshell to execute the "cat /etc/passwd" command

```bash
http://172.16.50.3/shell.php?cmd=cat%20/etc/passwd
```

* `%20` is URL encoding for a space character 

<img width="786" height="208" alt="image" src="https://github.com/user-attachments/assets/1f5c2bc5-141d-4d10-bdfc-1e6c26df1c4e" />


## Find the alert triggered by the above step in apaches error logs on web01

<img width="1170" height="167" alt="image" src="https://github.com/user-attachments/assets/d48f7849-fa41-44cc-8c2a-8374897916e1" />

## Find the same alert triggered in the wazuh dashboard

<img width="539" height="305" alt="image" src="https://github.com/user-attachments/assets/2d8b5b78-aee5-457b-a1dc-e8276341947e" />

