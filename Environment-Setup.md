# Lab

<img width="724" height="443" alt="image" src="https://github.com/user-attachments/assets/44a2fc07-f898-49ac-a21a-394a3735c89b" />

## rw01 Config

**Linux system based upon Ubuntu (xubuntu) that will be used to test your firewall defenses**

* Change Password for champuser, `passwd` (Lacrossekid3)
* Add a new sudo user
   * `sudo adduser connor`
* Make new user, sudo privileged user
   * `sudo usermod -aG sudo connor`
* Set Hostname 
   * `sudo hostnamectl set-hostname rw01-connor`
* Network Config using `nmtui`
   * Edit a connection > Wired Connection 1 > Manual IPv4 Configuration > `10.0.17.18/24`
   * DNS and Default Gateway are both `10.0.17.2`


## fw01 Config

**VyOS is a fully functional but console based network appliance that will be used as a router and firewall**
   
**Configure, Commit, Save and Exit … Learn this!**

VyOS configuration is very similar to Cisco.  Changes are made to the running configuration by entering “configure” mode.  These changes are applied to the running configuration via “commit”.  The changes persist after reload only if you “save” them.  You leave configuration mode via the “exit” command.

### Add the DMZ and LAN network Devices

<img width="505" height="176" alt="image" src="https://github.com/user-attachments/assets/0c3d69a4-ab78-47bb-9670-0ef8a31ecf7a" />

<img width="447" height="174" alt="image" src="https://github.com/user-attachments/assets/f1cf4894-b179-4428-9bc5-550c70a94f5f" />

### Setting the Hostname

```bash 
configure
set system host-name fw01-savannah
commit 
save
exit
```

### Set a Description and IP Address for each Interface (`eth0`, `eth1`, `eth2`)

```bash
configure
set interfaces ethernet eth0 description SEC350-WAN
set interfaces ethernet eth1 description SAVANNAH-DMZ
set interfaces ethernet eth2 description SAVANNAH-LAN
set interfaces ethernet eth0 address 10.0.17.113/24
set interfaces ethernet eth1 address 172.16.50.2/29
set interfaces ethernet eth2 address 172.16.150.2/24
commit 
save
```
<img width="1106" height="366" alt="image" src="https://github.com/user-attachments/assets/1d2a8dc0-5ae0-4ae9-9533-50e513a29a64" />

### Gateway and DNS

The SEC350-WAN interface on fw01 needs to be informed on how to get out to the internet.  We will set both the default gateway and DNS server to the SEC350-Gateway Firewall at 10.0.17.2.

```bash
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2 
set system name-server 10.0.17.2
commit 
save
```

## web01 Config (Rocky Web Server)

**Web01 is a Rocky Web Server that should be placed on the DMZ Network with the IP Address of 172.16.50.3/29**

### Make sure web01 is on the DMZ network

<img width="496" height="200" alt="image" src="https://github.com/user-attachments/assets/def86045-3209-4b41-8b99-6591fa6da5d2" />

### Add a new sudo user

```bash 
adduser connor
passwd connor
usermod -aG wheel connor
```
### Hostname using `nmtui` (make sure in root)
   * Set Hostname > "web01-connor"

### Network Config using `nmtui`
   * Edit a connection > ens18 > Manual IPv4 Configuration > `172.16.50.3/29`
   * DNS and Default Gateway are both `172.16.50.2`


## Configuring fw01 for NAT and DNS Forwarding on fw01

### NAT

```bash
configure
set nat source rule 10 description "NAT FROM DMZ to WAN" 
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit 
save
```

<img width="625" height="295" alt="image" src="https://github.com/user-attachments/assets/11e16347-7f01-4bc3-af09-e8deebec84fb" />

### DNS Forwarding 

```bash
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
commit
save
```

## log01 Config

We are going to initially put our log server on the DMZ network, & later we will place this server in a segmented area of our network.

### Make sure log01 is on the DMZ network

<img width="479" height="169" alt="image" src="https://github.com/user-attachments/assets/6d82b3a2-4316-4231-84f3-bc925a4bdbfa" />

### Add a new sudo user

```bash 
adduser connor
passwd connor
usermod -aG wheel connor
```
### Hostname using `nmtui` (make sure in root)
   * Set Hostname > "log01-connor"

### Network Config using `nmtui`
   * Edit a connection > ens18 > Manual IPv4 Configuration > `172.16.50.5/29`
   * DNS and Default Gateway are both `172.16.50.2`

## Configuring httpd on web01

### Install 

`sudo yum install -y httpd`

### Add ports 80 (http) and 443 (https) tcp 

```bash
firewall-cmd --permanent --add-port=80/tcp
firewall-cmd --permanent --add-port=443/tcp
firewall-cmd --reload
firewall-cmd --query-port=80/tcp
firewall-cmd --query-port=443/tcp
systemctl start httpd
systemctl enable httpd
systemctl status httpd
```

## Testing httpd, configured on web01, from rw01

* rw01's default gateway is 10.0.17.2, we need to tell it that any address in your DMZ should route via your firewall’s WAN interface. We do this with a static route on rw01.
* In this case, we are saying that anything addressed to the 172.16.50.0/29 network will go through the 10.0.17.118 (WAN) router.

### Steps

1. <img width="296" height="167" alt="image" src="https://github.com/user-attachments/assets/1c59c24b-fb8e-4024-a249-077fbc459753" />

2. <img width="470" height="129" alt="image" src="https://github.com/user-attachments/assets/66651e32-ae0a-4642-83a8-10521d16e71c" />

3. <img width="460" height="413" alt="image" src="https://github.com/user-attachments/assets/3189f6ef-1284-4b51-a392-4fc03069c61e" />

4. <img width="348" height="214" alt="image" src="https://github.com/user-attachments/assets/3100dfd9-3fbc-4491-a7e0-198722ba11aa" />

### Save Configs

* nmtui > Edit a Connection > deactive > activate


## Configuring rsyslog services on log01

log01 will be receiving syslog traffic from fw01 and web01. Allow UDP and TCP 514 for syslog traffic permanently. 

### rsyslog Install

```bash
sudo yum install -y rsyslog
sudo systemctl start rsyslog
sudo systemctl enable --now rsyslog
sudo systemctl status rsyslog
```

### Allow UDP and TCP port 514 for syslog traffic permanently

```bash
sudo firewall-cmd --permanent --add-port=514/udp
sudo firewall-cmd --permanent --add-port=514/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```
<img width="358" height="185" alt="image" src="https://github.com/user-attachments/assets/248df720-db5a-453f-8158-3737e01674f4" />

## Modify the rsyslog config file

On log01, the /etc/rsyslog.conf file needs to be modified to receive syslog messages over ports 514 tcp and udp

`sudo nano /etc/rsyslog.conf`

<img width="386" height="123" alt="image" src="https://github.com/user-attachments/assets/788e6fa2-584f-46b5-b371-bd18d9f87d53" />

`sudo systemctl restart rsyslog`


## Configuring rsyslog client on web01

<img width="723" height="45" alt="image" src="https://github.com/user-attachments/assets/f55782a5-1be6-45d8-ae05-15ea66d846d6" />

<img width="671" height="132" alt="image" src="https://github.com/user-attachments/assets/815d3428-8e32-4d31-b6c9-b7fca25c0103" />

Create the above file, `/etc/rsyslog.d/sec350.conf` and restart rsyslog on web01


## Test rsyslog messaging from web01 to log01

### On log01, tail -f the /var/log/messages file

`sudo tail -f /var/log/messages`

### On web01, use the local logger utility to send a syslog message

```bash 
sudo systemctl restart rsyslog
logger -t test TESTFROMWEB01TOLOG01
```

**Message Recieved on log01**

<img width="986" height="183" alt="image" src="https://github.com/user-attachments/assets/4f4f70fb-c074-4027-8af4-f4a591113f4f" />


# Important Info 

## What is NAT 



