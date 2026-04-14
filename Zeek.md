# Lab


## Reconfigure mgmt01 (now becomes Zeek)

### Adapters

mgmt01 was initially on the LAN, we are going to swap the inital adapter that was on the LAN to DMZ as well as add another adapter thats on MGMT01   

Adapter 1: SEC350-MGMT   
Adapter 2: SEC350-DMZ

### Networking with two interfaces

```bash
nmtui
```

#### DMZ interface

<img width="511" height="466" alt="image" src="https://github.com/user-attachments/assets/d5cd8a23-df88-4367-9137-5d8682eaa312" />

#### MGMT interface

<img width="515" height="448" alt="image" src="https://github.com/user-attachments/assets/6a160bdf-0322-4468-a6c8-cabab91d05ee" />


### Rename hostname

```bash
sudo hostnamectl set-hostname zeek-connor
```

## Firewall Rules

### On edge01 allow zeek internet access temporarily

Zeek needs temporary internet access from the DMZ to download and install the Zeek software package and NTP from external repositories, after which you can disable the rule to lock it back down. The DMZ interface connects directly to edge01 which already has a direct path to the WAN, making it the simpler route for internet access

```bash
set firewall ipv4 name DMZ-to-WAN rule 100 action accept
set firewall ipv4 name DMZ-to-WAN rule 100 source address 172.16.50.6
set firewall ipv4 name DMZ-to-WAN rule 100 description "Temp internet for zeek"
```

### Allow NTP for all of DMZ 

**NTP** (Network Time Protocol) synchronizes system clocks across all devices by connecting to time servers on the internet, ensuring every machine has the accurate current time. Allowing NTP for all DMZ systems is critical because Zeek and other security tools need accurate timestamps on logs from all systems to properly correlate events and investigate incidents - if clocks are off by even a few minutes, it becomes impossible to piece together what happened when

```bash
set firewall ipv4 name DMZ-to-WAN rule 15 action accept
set firewall ipv4 name DMZ-to-WAN rule 15 source address 172.16.50.0/29
set firewall ipv4 name DMZ-to-WAN rule 15 destination port 123
set firewall ipv4 name DMZ-to-WAN rule 15 protocol udp
set firewall ipv4 name DMZ-to-WAN rule 15 description "Allow NTP for DMZ"
```


## Install NTP

```bash
sudo apt install ntp -y
sudo systemctl enable ntp
sudo systemctl start ntp
```


## Install Zeek

Zeek is a network monitoring tool that captures and analyzes network traffic, creating detailed logs about connections, protocols, and activities happening on the network (like DNS queries, HTTP requests, SSH sessions, and RDP connections). In this lab, it's being used to monitor DMZ and MGMT network traffic by processing packet captures from edge01, generating human-readable logs that help identify what systems are communicating with each other and detect potentially suspicious behavior.

```bash
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list

curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/zeek.gpg > /dev/null

sudo apt update
sudo apt install zeek -y
```

* Echo command adds the Zeek repository URL to Ubuntu's list of software sources so apt knows where to download Zeek from
* Curl command downloads and installs the repository's security key so Ubuntu can verify the packages are authentic and safe

## Configure Zeek

### Backup node.cfg

The node.cfg file defines how Zeek's monitoring cluster is configured (which interfaces to monitor, what roles different components have), and we back it up before replacing it with our custom configuration so we can reference the original settings or restore them if something goes wrong

```bash
sudo mv /opt/zeek/etc/node.cfg /opt/zeek/etc/node.orig
```

### Create new node.cf

```bash
nano /opt/zeek/etc/node.orig
```

<img width="488" height="315" alt="image" src="https://github.com/user-attachments/assets/7385f900-8433-4893-8696-179c0df62825" />      


**logger** - Writes all the network logs to disk (dns.log, http.log, ssh.log, etc.)   
**manager** - Coordinates the whole Zeek system, makes policy decisions, tells other components what to do    
**proxy** - Sits between workers and manager, handles load balancing and reduces workload on the manager   
**worker** - Does the actual work of analyzing network traffic on a specific interface and detecting suspicious activity

### Configure Networks

```bash
sudo nano /opt/zeek/etc/networks.cfg
```

<img width="590" height="187" alt="image" src="https://github.com/user-attachments/assets/c03f9445-c3d3-4e1c-97ef-8b4f8496d236" />


This tells Zeek which IP ranges are your internal networks so it can categorize traffic as internal (DMZ or MGMT) versus external, making it easier to identify when internal systems are talking to each other versus when they're communicating with the outside world


### Enable JSON logging

```bash
sudo nano /opt/zeek/share/zeek/site/local.zeek
```

<img width="598" height="122" alt="image" src="https://github.com/user-attachments/assets/224eeb84-2c67-4ea5-bca6-179fd24b1f1c" />

This tells Zeek to output its logs in JSON format instead of the default pipe-delimited format, making them easier to read and parse with tools like jq

### Set log rotation

```bash
sudo nano /opt/zeek/etc/zeekctl.cfg
```
<img width="589" height="279" alt="image" src="https://github.com/user-attachments/assets/eb6219c1-d502-47ee-abc4-2f7796b25b54" />

This sets Zeek to create new log files every 86400 seconds (24 hours), preventing logs from growing infinitely large and making them easier to archive and analyze by day


## Add Zeek to Root path

Zeek's binaries are installed in `/opt/zeek/bin` which isn't in the default PATH, so adding it lets you run Zeek commands like `zeekctl` from anywhere without typing the full path. Zeek operations require root privileges, so we add it to root's PATH specifically so root can easily access the commands

```bash
sudo nano /root/.profile
```

<img width="468" height="177" alt="image" src="https://github.com/user-attachments/assets/0154e0ad-fa27-45c8-aec7-6f54947a0b73" />


```bash 
sudo -i
source /root/.profile
echo $PATH
```

### Deploy Zeek

```bash
zeekctl deploy
zeekctl status
```

<img width="510" height="388" alt="image" src="https://github.com/user-attachments/assets/5af34fcb-71ee-48c3-9f40-e42954bb4624" />


## Capturing and Analyzing Traffic

### On edge01 capture DNS traffic

```bash
timeout 60 tcpdump -i eth1 -w /tmp/dns_capture.pcap port 53
```

This captures all DNS traffic (port 53) on the eth2 interface for 60 seconds and saves it to a pcap file at /tmp/dns_capture.pcap


#### While capture is running, on wks01

Browse to a website

<img width="633" height="252" alt="image" src="https://github.com/user-attachments/assets/6ef0d54a-ae7a-4197-9c21-a2828809c6d4" />


Run nslookup google.com

<img width="362" height="248" alt="image" src="https://github.com/user-attachments/assets/6eb42781-a0bb-453c-b116-8bdbfd4c7911" />


### On edge01 copy the pcap to zeek

```bash
scp /tmp/dns_capture.pcap connor@172.16.50.6:/home/connor/
```

### On zeek process the pcap

```bash
/opt/zeek/bin/zeek -C -r /home/connor/dns_capture.pcap policy/tuning/json-logs.zeek
```

This processes the saved pcap file offline with Zeek, analyzing the network traffic in it and generating log files (like dns.log, http.log, etc.) in JSON format instead of reading live traffic




