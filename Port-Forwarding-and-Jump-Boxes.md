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
set nat destination rule 10 translation port 80
commit save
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

### Adjust the firewall rules from LAN-TO-DMZ  such that mgmt01 can ssh into any server on the DMZ

```bash
set firewall name LAN-to-DMZ rule 20 action accept
set firewall name LAN-to-DMZ rule 20 description 'Allow 22/TCP from mgmt01 to DMZ'
set firewall name LAN-to-DMZ rule 20 destination address '172.16.50.0/29'
set firewall name LAN-to-DMZ rule 20 destination port '22'
set firewall name LAN-to-DMZ rule 20 protocol 'tcp'
set firewall name LAN-to-DMZ rule 20 source address '172.16.150.10'
commit save
```

* This has already been configured in a previous lab but is good review

### Make sure that fw01 is only listening for SSH on the LAN interface (172.16.150.2) and not on all interfaces (0.0.0.0/0)

If SSH listens on all interfaces (0.0.0.0), it's exposed on the WAN, DMZ, and LAN, meaning attackers from the internet or compromised DMZ servers could try to break into your firewall. By setting it to only listen on the LAN interface (172.16.150.2), SSH is only accessible from your trusted internal management network, so external attackers and DMZ systems can't even attempt to connect to it.

```bash
set service ssh listen-address 172.16.150.2
delete service ssh listen-address 0.0.0.0
commit save
```

## Key Generation on rw01

On rw01, create a dedicated keypair that will only be used for ssh access to jump

```bash
ssh-keygen -t ed25519 -C "jump-access-key" -f ~/.ssh/jump_key
```

## Passwordless user on jump

```bash
sudo adduser --disabled-password connor-jump
```

## Create a port forward for tcp/22 (ssh) on the firewall and have it redirected to jump 

This is so we are then able to copy rw01's public key to jump. This redirects any ssh traffic to 172.16.50.4

```bash
set nat destination rule 20 description "SSH->JUMP"
set nat destination rule 20 destination port 22
set nat destination rule 20 inbound-interface name eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
commit save
```

### Adjust WAN-TO-DMZ to allow SSH from WAN into jump

This is also so we are then able to copy rw01's public key to jump. This actually allows the traffic to go through

```bash
set firewall ipv4 name WAN-to-DMZ rule 20 action accept
set firewall ipv4 name WAN-to-DMZ rule 20 description "Allow SSH from WAN to jump"
set firewall ipv4 name WAN-to-DMZ rule 20 source address 10.0.17.0/24
set firewall ipv4 name WAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall ipv4 name WAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name WAN-to-DMZ rule 20 protocol tcp
commit save
```

## Copying the public key from rw01 to jump

### On jump as a sudo user create the .ssh directory and authorized_keys file

```bash
sudo mkdir -p /home/connor-jump/.ssh
sudo touch /home/connor-jump/.ssh/authorized_keys
sudo chmod 700 /home/connor-jump/.ssh
sudo chmod 600 /home/connor-jump/.ssh/authorized_keys
sudo chown -R connor-jump:connor-jump /home/connor-jump/.ssh
```

`sudo mkdir -p /home/connor-jump/.ssh` - Creates the .ssh directory inside connor-jump's home folder (the -p flag creates parent directories if needed and doesn't error if it already exists)   
`sudo touch /home/connor-jump/.ssh/authorized_keys` - Creates an empty file called authorized_keys where SSH public keys will be stored   
`sudo chmod 700 /home/connor-jump/.ssh` - Sets directory permissions to 700 (only the owner can read/write/execute, everyone else has no access) - SSH requires this for security   
`sudo chmod 600 /home/connor-jump/.ssh/authorized_keys` - Sets file permissions to 600 (only the owner can read/write, everyone else has no access) - SSH requires this for security   
`sudo chown -R connor-jump:connor-jump /home/connor-jump/.ssh` - Changes ownership of the .ssh directory and everything inside it to be owned by the connor-jump user and group (the -R means recursive, so it applies to all files inside)


### Copy the public key from rw01 to jump

I typed it out by hand, not suggested

```bash
nano /home/connor-jump/.ssh/authorized_keys
```

## Attempt your SSH from web01 to your fw01's eth0 address

```bash
ssh -i ~/.ssh/jump_key connor-jump@10.0.17.118
```
* This is to show the port-forwarding in action as 10.0.17.118 is the WAN's IP, yet it redirects you to jump's IP and attempts ssh access against the jump user and ip

<img width="516" height="317" alt="image" src="https://github.com/user-attachments/assets/6b84e1d0-75e9-49d1-b064-130f3dfc02b7" />

## Wazuh Agent on jump

### On mgmt01 

Via the wazuh dashboard select Agents > Deploy a new agent
* Make sure you have the configurations correctly

<img width="605" height="62" alt="image" src="https://github.com/user-attachments/assets/f2c1d0fe-a56d-47c8-9e0e-deca440baa9a" />

Run the above command on mgmt01

### SCP the package from mgmt01 to jump

SCP (Secure Copy Protocol) is a command that copies files between computers over SSH, letting you securely transfer files across the network using the same authentication as SSH.

```bash
scp wazuh-agent-4.3.11.deb connor@172.16.50.4:/home/connor/
```

### Install the agent on jump

```bash
ssh connor@172.16.50.4
sudo WAZUH_MANAGER='172.16.200.10' dpkg -i ~/wazuh-agent-4.3.11.deb
```

### Start and enable the agent

```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

