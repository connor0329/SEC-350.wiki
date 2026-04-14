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


sudo apt install zeek -y
```

* Echo command adds the Zeek repository URL to Ubuntu's list of software sources so apt knows where to download Zeek from
* Curl command downloads and installs the repository's security key so Ubuntu can verify the packages are authentic and safe



