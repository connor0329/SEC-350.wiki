# Lab

<img width="756" height="420" alt="image" src="https://github.com/user-attachments/assets/c8b18867-611b-411a-b661-518f0ca1f343" />


This lab sets up a centralized logging system with proper timestamp formatting. We start by configuring rsyslog on RW01, Web01, and Log01 to include timezone information and more precise timestamps in log entries. Next, we deploy a management system (mgmt01) on the LAN and install Chrome Remote Desktopdfdfdfdfdfdf for easier remote access. We then create a custom rsyslog configuration file on the log server that automatically organizes incoming logs by hostname, date, and process name. The second half of the lab involves forwarding authentication events from Web01 and FW01 to our log server, allowing us to track login attempts and authentication failures in one place. Along the way, we configure necessary network settings like NAT rules and DNS forwarding, and document procedures for password changes, SSH key authentication, and VyOS syslog configuration.

## Timezones 

> [!NOTE]
> You will see very quickly that none of your systems record the timezone within the syslog entry.  Without this data, it is challenging to develop a cohesive timeline for events that span multiple log sources and multiple time zones. We are going to fix this.

The following screenshot demonstrates what we are talking about.  Though the date is set for EST, the specific log entry that may or may not be forwarded to a log server has no indication of the timezone or the year.

<img width="434" height="84" alt="image" src="https://github.com/user-attachments/assets/855c54e4-2288-4fb3-9ee6-c055adaf389a" />

### rw01

#### Edit the main rsyslog.conf file 

`sudo nano /etc/rsyslog.conf`

<img width="434" height="255" alt="image" src="https://github.com/user-attachments/assets/c2210be2-682c-412b-b76d-88fa9269a74a" />

* Comment out the above line in the rsyslog line 
* By default, rsyslog does not use high precision timestamps

`sudo systemctl restart rsyslog`


#### Deliverable 1 

Provide a screenshot that shows increased fidelity as well as timezone/offset information on rw01.

<img width="434" height="60" alt="image" src="https://github.com/user-attachments/assets/4dfecf4b-911c-4cf9-a9f0-5aa88aedd752" />


### web01

#### Edit the main rsyslog.conf file 

`sudo nano /etc/rsyslog.conf`

<img width="687" height="311" alt="image" src="https://github.com/user-attachments/assets/3b9852d0-ed2a-4928-a924-ef8a5c0d1b15" />

* Comment out the above rsyslog line

`sudo systemctl restart rsyslog`

#### Deliverable 2

Provide a screenshot that shows increased fidelity as well as timezone/offset information on web01

<img width="499" height="41" alt="image" src="https://github.com/user-attachments/assets/88f665e7-6383-44c5-b74d-322ef9e05171" />

### log01

#### Edit the main rsyslog.conf file

`sudo nano /etc/rsyslog.conf`

<img width="687" height="311" alt="image" src="https://github.com/user-attachments/assets/3b9852d0-ed2a-4928-a924-ef8a5c0d1b15" />

`sudo systemctl restart rsyslog`

#### Deliverable 3

Provide a screenshot similar to the one below that shows increased fidelity as well as timezone/offset information for log01

<img width="476" height="54" alt="image" src="https://github.com/user-attachments/assets/1aa86819-7912-4c99-9040-4687f2198042" />


## Set up mgmt01

mgmt01 is an xubuntu system that will be used to simplify remote management, giving you the ability to copy/paste to your internal systems to include VyOS.

### Make sure it's on the LAN

<img width="458" height="174" alt="image" src="https://github.com/user-attachments/assets/3c68ffe5-fab8-4b47-8335-608a3f59f0af" />

### Sudo User 

```bash
sudo adduser connor
sudo usermod -aG sudo connor
```

### Hostname

`sudo hostnamectl set-hostname mgmt01-connor`


### Networking (nmtui)

* Edit a connection > Wired connection 1 > Manual IPv4 Configuration > 172.16.150.10/24
* Gateway and DNS are both 172.16.150.2


## LAN NAT Rule and DNS Forwarding on fw01

> [!NOTE] 
Remember that NAT source rule for DMZ from Week 1? You need to do something similar for the LAN make sure to add additional DNS forwarding entries to take in account the new listening address as well as the allowed ip addresses for the LAN.

### NAT Rule

```bash
configure 
set nat source rule 20 description "NAT FROM DMZ to LAN"
set nat source rule 20 outbound-interface name 'eth0'
set nat source rule 20 source address 172.16.150.0/24 
set nat source rule 20 translation address masquerade
commit 
save
```
<img width="580" height="295" alt="image" src="https://github.com/user-attachments/assets/36b8bee8-993f-4df7-8d35-b2e7e6780ec4" />

### DNS Forwarding 

```bash
configure
set service dns forwarding listen-address 172.16.150.2 
set service dns forwarding allow-from 172.16.150.0/24 
commit 
save
```
<img width="644" height="148" alt="image" src="https://github.com/user-attachments/assets/ee27ef3a-5f70-460e-b223-4b7d672045be" />


### Deliverable 4

Using a chrome remote desktop session on mgmt01, ssh into your log01's named user account

<img width="577" height="130" alt="image" src="https://github.com/user-attachments/assets/5f411963-0e43-4b06-bd79-e7fe0db18f9e" />

## Log Organization on log01

> [!NOTE]
Having all of our remote logs stuffed into log01's  /var/log/messages or /var/log/secure is not helpful. Remote logs should be segregated and ideally stored on reliable and redundant storage in a manner that supports dealing with discrete event types. We are going to store logs in a directory hierarchy in order to provide this organization.

### Comment out the changes made from Week 1 in the /etc/rsyslog.conf file

`sudo nano /etc/rsyslog.conf`

<img width="434" height="161" alt="image" src="https://github.com/user-attachments/assets/c355184e-de79-47ad-931c-1f82c05db6be" />

### Custom rsyslog Drop-in file 

This configuration file (03-sec350.conf) will dynamically create and name files based upon hostname, date and process name. Input over udp 514 is associated with the RemoteDevice ruleset, which in turn uses the dynamic template configuration called “DynFile”.

```bash
cd /etc/rsyslog.d
sudo wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
systemctl restart rsyslog
```

### Testing the Configuration (using log01 and web01)

#### On web01

`logger -t I am testing rsyslog from web01`

#### On log01

<img width="514" height="112" alt="image" src="https://github.com/user-attachments/assets/d67f65af-5170-4739-aa39-5cdf748e36e0" />
<img width="588" height="30" alt="image" src="https://github.com/user-attachments/assets/39357f7a-e94d-4db9-964b-e5a1e851e46e" />

* Above is Deliverable 5 

## Logging Authorization Events

### web01

We are going to modify the rsyslog client configuration on web01 so that authentication events are forwarded to our log server

`nano /etc/rsyslog.d/sec350.conf`

<img width="978" height="81" alt="image" src="https://github.com/user-attachments/assets/a92f17dc-e569-4af5-b02a-ab4cd16c8dd7" />

* Add the above line

### Testing using rw01 and web01

#### rw01

SSH into web01 from rw01, & make sure you type the wrong password at least once. 

<img width="435" height="96" alt="image" src="https://github.com/user-attachments/assets/251e614b-fd34-47c2-acd2-1d7537a55626" />

`sudo systemctl restart rsyslog`

#### web01

`sudo cat /var/log/remote-syslog/web01-connor/2026.01.27.sshd.log`

<img width="983" height="88" alt="image" src="https://github.com/user-attachments/assets/abe1ebd6-299b-4100-b983-a1efd8fb74a7" />


#### Deliverable 6 

Login to log01 via mgmt01, Take a screenshot showing the failed login from your mgmt01 linux system

<img width="938" height="256" alt="image" src="https://github.com/user-attachments/assets/976a533d-4630-480b-a91b-ba19a35e4608" />


### fw01

> [!NOTE]
We are going to adjust the VyOS configuration to send authentication messages from fw01 to log01.  Note, VyOS does produce a ton of seemingly innocuous authentication messages which we are going to have to deal with at some point.


```bash
configure
set system syslog remote 172.16.50.5 facility authpriv level info
commit
save
```

### Deliverable 7

Submit  a screenshot showing the tree structure of log01 /var/log/remote-syslog directory as well as the contents of a failed login message from fw01.

* Create a few failed login attempts on fw01

<img width="985" height="322" alt="image" src="https://github.com/user-attachments/assets/33b9b58e-54c9-481e-a6eb-0e0953fdd845" />

















