# Lab

### rw01 Config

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


### fw01 Config

vyOS is a fully functional but console based network appliance that will be used as a router and firewall
   
 
   
