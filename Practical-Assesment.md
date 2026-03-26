# Lab

## Configure edge01 (new firewall)

### Set hostname

```bash
set system host-name edge01-connor
```

### Configure interfaces 

```bash
set interfaces ethernet eth0 address 10.0.17.118/24
set interfaces ethernet eth0 description SEC350-WAN
set interfaces ethernet eth1 address 172.16.150.2/24
set interfaces ethernet eth1 description CONNOR-LAN
set interfaces ethernet eth2 address 172.16.50.2/29
set interfaces ethernet eth2 description CONNOR-DMZ
```

### Gateway and DNS 

```bash
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
```

### NAT source rules (DMZ, LAN, MGMT to WAN)

NAT source rules translate private internal IP addresses to the firewall's public WAN address when traffic goes out to the internet

```bash
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
set nat source rule 10 description "NAT FROM DMZ to WAN"

set nat source rule 20 outbound-interface name eth0
set nat source rule 20 source address 172.16.150.0/24
set nat source rule 20 translation address masquerade
set nat source rule 20 description "NAT FROM LAN to WAN"

set nat source rule 30 outbound-interface name eth0
set nat source rule 30 source address 172.16.200.0/28
set nat source rule 30 translation address masquerade
set nat source rule 30 description "NAT FROM MGMT to WAN"
```

### DNS Forwarding 

```bset service dns forwarding listen-address 172.16.50.2
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding allow-from 172.16.150.0/24
set service dns forwarding allow-from 172.16.200.0/28
set service dns forwarding systemash
```

`listen-address` - The IP addresses where edge01 listens for DNS requests:

* 172.16.50.2 = DMZ interface (nginx, jump can use this as DNS)
* 172.16.150.2 = LAN interface (wks01, mgmt01, dhcp clients can use this as DNS)

`allow-from` - Which networks are allowed to send DNS queries to edge01:

* 172.16.50.0/29 = DMZ network can query
* 172.16.150.0/24 = LAN network can query
* 172.16.200.0/28 = MGMT network can query (through fw-mgmt)

### RIP (advertise DMZ to fw-mgmt)

```bash
set protocols rip interface eth2
set protocols rip network 172.16.50.0/29
```

### SSH listen only on LAN

```bash
set service ssh listen-address 172.16.150.2
set service ssh port 22
```

## Configure nginx

Nginx is a web server software that serves websites and handles HTTP requests, similar to Apache. In this lab it's replacing web01 and serving a simple webpage from the DMZ that users can access through port forwarding on the firewall.

### Network

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

```yaml
network:
  ethernets:
    ens18:
      dhcp4: false
      addresses:
        - 172.16.50.3/29
      nameservers:
        addresses:
          - 172.16.50.2
      routes:
        - to: default
          via: 172.16.50.2
  version: 2
```

```bash
sudo netplan apply
```

### Set hostname

```bash
sudo hostnamectl set-hostname nginx-connor
```

### Create sudo user

```bash
sudo adduser connor
sudo usermod -aG sudo connor
```

### Install nginx

```bash
sudo apt update
sudo apt install nginx -y
```

### Delete the default welcome page

```bash
sudo rm /var/www/html/index.nginx-debian.html
```

### Create an index page with your hostname as its content

```bash
echo "nginx-connor" | sudo tee /var/www/html/index.html
sudo systemctl restart nginx
```

### Test

```bash
ping champlain.edu
```

## Configure traveler (Windows)

### Network

<img width="320" height="298" alt="image" src="https://github.com/user-attachments/assets/c6bdac16-b821-4c15-b059-4d447765d68b" />

### Hostname

<img width="641" height="507" alt="image" src="https://github.com/user-attachments/assets/3b3642b2-ca9b-4d41-816c-97c083e162b2" />

### Admin User

<img width="321" height="365" alt="image" src="https://github.com/user-attachments/assets/1846427c-b5e1-498b-81ae-0ce1fb9c561a" />


## Port forwarding on edge01

Port forwarding rules redirect incoming traffic that hits edge01's WAN interface to specific servers inside the network - when someone connects to 10.0.17.118:80, it gets forwarded to nginx at 172.16.50.3:80, and connections to 10.0.17.118:22 get forwarded to jump at 172.16.50.4:22. This lets external users access internal services without knowing or being able to reach the actual internal IP addresses directly.

### HTTP to nginx

```bash
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
set nat destination rule 10 protocol tcp
set nat destination rule 10 destination port 80
set nat destination rule 10 description "HTTP->NGINX"
```

### SSH to jump

```bash
set nat destination rule 20 inbound-interface name eth0
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
set nat destination rule 20 protocol tcp
set nat destination rule 20 destination port 22
set nat destination rule 20 description "SSH->JUMP"
```

### Test from traveler

```bash
curl http://10.0.17.118
```


## Wazuh agent on nginx

### 


## Firewall zones on edge01

### Create zones

```bash
set firewall zone WAN member interface eth0
set firewall zone LAN member interface eth1
set firewall zone DMZ member interface eth2
```

### Create all firewalls with default drop and log

#### WAN-to-DMZ

```bash
set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name WAN-to-DMZ default-log
set firewall ipv4 name WAN-to-DMZ rule 1 action accept
set firewall ipv4 name WAN-to-DMZ rule 1 state established
set firewall ipv4 name WAN-to-DMZ rule 1 description "Allow established back"
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp
set firewall ipv4 name WAN-to-DMZ rule 10 description "Allow HTTP to nginx"
set firewall ipv4 name WAN-to-DMZ rule 20 action accept
set firewall ipv4 name WAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall ipv4 name WAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name WAN-to-DMZ rule 20 protocol tcp
set firewall ipv4 name WAN-to-DMZ rule 20 description "Allow SSH to jump"
```

#### DMZ-to-WAN

```bash
set firewall ipv4 name DMZ-to-WAN default-action drop
set firewall ipv4 name DMZ-to-WAN default-log
set firewall ipv4 name DMZ-to-WAN rule 1 action accept
set firewall ipv4 name DMZ-to-WAN rule 1 state established
set firewall ipv4 name DMZ-to-WAN rule 1 description "Allow established back"
```

#### WAN-to-LAN

```bash
set firewall ipv4 name WAN-to-LAN default-action drop
set firewall ipv4 name WAN-to-LAN default-log
set firewall ipv4 name WAN-to-LAN rule 1 action accept
set firewall ipv4 name WAN-to-LAN rule 1 state established
set firewall ipv4 name WAN-to-LAN rule 1 description "Allow established back"
```

#### LAN-to-WAN

```bash
set firewall ipv4 name LAN-to-WAN default-action drop
set firewall ipv4 name LAN-to-WAN default-log
set firewall ipv4 name LAN-to-WAN rule 1 action accept
set firewall ipv4 name LAN-to-WAN rule 1 description "Allow all LAN to WAN"
```

#### DMZ-to-LAN

```bash
set firewall ipv4 name DMZ-to-LAN default-action drop
set firewall ipv4 name DMZ-to-LAN default-log
set firewall ipv4 name DMZ-to-LAN rule 1 action accept
set firewall ipv4 name DMZ-to-LAN rule 1 state established
set firewall ipv4 name DMZ-to-LAN rule 1 description "Allow established back"
set firewall ipv4 name DMZ-to-LAN rule 10 action accept
set firewall ipv4 name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514,1515
set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp
set firewall ipv4 name DMZ-to-LAN rule 10 description "Allow Wazuh agent to server"
```


#### LAN-to-DMZ

```bash
set firewall ipv4 name LAN-to-DMZ default-action drop
set firewall ipv4 name LAN-to-DMZ default-log
set firewall ipv4 name LAN-to-DMZ rule 1 action accept
set firewall ipv4 name LAN-to-DMZ rule 1 state established
set firewall ipv4 name LAN-to-DMZ rule 1 description "Allow established back"
set firewall ipv4 name LAN-to-DMZ rule 10 action accept
set firewall ipv4 name LAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name LAN-to-DMZ rule 10 destination port 80
set firewall ipv4 name LAN-to-DMZ rule 10 protocol tcp
set firewall ipv4 name LAN-to-DMZ rule 10 description "Allow HTTP to nginx"
set firewall ipv4 name LAN-to-DMZ rule 20 action accept
set firewall ipv4 name LAN-to-DMZ rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-DMZ rule 20 destination address 172.16.50.0/29
set firewall ipv4 name LAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp
set firewall ipv4 name LAN-to-DMZ rule 20 description "Allow SSH from mgmt01 to DMZ"
```

#### Link firewalls to zones

```bash
set firewall zone WAN from DMZ firewall name DMZ-to-WAN
set firewall zone WAN from LAN firewall name LAN-to-WAN
set firewall zone DMZ from WAN firewall name WAN-to-DMZ
set firewall zone DMZ from LAN firewall name LAN-to-DMZ
set firewall zone LAN from WAN firewall name WAN-to-LAN
set firewall zone LAN from DMZ firewall name DMZ-to-LAN
```

## DHCP Server

### Install dhcp server

```bash
sudo apt update
sudo apt install isc-dhcp-server -y
```

### Config

```bash
sudo nano /etc/dhcp/dhcpd.conf
```

<img width="300" height="78" alt="image" src="https://github.com/user-attachments/assets/7cae9f4f-b5df-409e-abd9-2c39cf99f766" />


```bash
sudo systemctl restart isc-dhcp-server
```