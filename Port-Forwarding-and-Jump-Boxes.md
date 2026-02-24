# Lab

## Remove your static route from rw01

> [!NOTE]
rw01 has a bit too much information about our internal DMZ network.  Specifically, rw01 knows the internal routing for our DMZ and used this information to create a static route from SEC350-WAN to the DMZ

### Before

<img width="477" height="69" alt="image" src="https://github.com/user-attachments/assets/abd4910a-63be-4bbb-b80f-4852fef5313c" />

### After

```bash
sudo ip route del 172.16.50.0/29 via 10.0.17.118
```

<img width="475" height="57" alt="image" src="https://github.com/user-attachments/assets/b0471700-7b0e-4952-b3ae-31e3f60c3e90" />

## Port Forwarding

We've worked with NAT source rules when dealing with traffic from inside the network going out to the WAN.  Now we are going to add a NAT destination rule (a.k.a. port forwarding) so that any port 80 traffic coming to our firewall's WAN/eth0 interface will be forwarded on to web01

```bash
set nat destination rule 10 description 'HTTP->WEB01'
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port '80'
```

`eth0` - WAN's interface     
`172.16.50.3` - web01's IP (Translates from WAN to web01)

## The Jump Box

> [!NOTE]
A Jump Box is a system, normally exposing SSH, RDP or a VPN port to a less secure network.  It is typically located within a DMZ and is used as an initial access point for remote administration.  Once authenticated to the Jump Box, you can leverage its position in the network to pivot to internal systems (so can an attacker).  It is regularly used in industry when someone needs network access.  The Jump Box needs to be resistant to Bruteforce password attacks and be watched like a hawk. Its access to internal networks should be restricted to what it needs and no more. We are going to deploy one of these to the DMZ for our external web admin to use when administering the web server.


### Config

#### Sudo User

```bash
sudo adduser connor
sudo usermod -aG sudo connor
su connor
```

#### Hostname

```bash
sudo hostnamectl set-hostname jump-connor
```

#### Networking 

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

<img width="270" height="207" alt="image" src="https://github.com/user-attachments/assets/06aa0694-9f42-4347-bc33-fd5ae4116c42" />

```bash
sudo netplan apply
```

## Firewalls and SSH

