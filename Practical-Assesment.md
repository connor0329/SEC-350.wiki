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

