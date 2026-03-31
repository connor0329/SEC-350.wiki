# Lab

This lab sets up a way to remotely access mgmt02's desktop from traveler on the internet without directly exposing the Remote Desktop service to outside attacks. Instead of opening port 3389 through the firewalls from WAN to MGMT, you create an encrypted SSH connection from traveler to the jump box that includes port forwarding instructions. When you connect Remote Desktop to localhost on traveler, the connection gets pushed through the existing SSH tunnel to jump, which then forwards it to mgmt02 on port 3389. From mgmt02's perspective, the RDP connection is coming from jump inside the DMZ, not from the internet. This gives you full remote desktop access to the management server while keeping RDP completely hidden from external networks - attackers scanning the WAN can't see or attack port 3389 because it's wrapped inside the SSH connection on port 22. The SSH tunnel acts like a private encrypted pipe that carries your RDP traffic safely through the firewalls without needing to poke holes for RDP specifically.

## Enable RDP

1. Right-click Start → System → Remote Desktop
2. Toggle Enable Remote Desktop to On
3. Click Confirm

## Edge01 - DMZ-to-LAN (allow jump to RDP into LAN)

```bash
configure
set firewall ipv4 name DMZ-to-LAN rule 20 action accept
set firewall ipv4 name DMZ-to-LAN rule 20 source address 172.16.50.4
set firewall ipv4 name DMZ-to-LAN rule 20 destination address 172.16.150.0/24
set firewall ipv4 name DMZ-to-LAN rule 20 destination port 3389
set firewall ipv4 name DMZ-to-LAN rule 20 protocol tcp
set firewall ipv4 name DMZ-to-LAN rule 20 description "Allow RDP from jump to LAN"
commit
save
```

## fw-mgmt - LAN-to-MGMT (allow RDP from LAN to reach mgmt02)

```bash
configure
set firewall ipv4 name LAN-to-MGMT rule 30 action accept
set firewall ipv4 name LAN-to-MGMT rule 30 destination address 172.16.200.11
set firewall ipv4 name LAN-to-MGMT rule 30 destination port 3389
set firewall ipv4 name LAN-to-MGMT rule 30 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 30 description "Allow RDP to mgmt02"
commit
save
```

## Create SSH tunnel from traveler

```bash
ssh -L 3389:172.16.200.11:3389 connor-jump@10.0.17.118 -i C:\Users\champuser\.ssh\jump_key
```

**The `-L 3389:172.16.200.11:3389` part does this:**

1. **SSH opens port 3389 on traveler (localhost)** and listens there
2. **Any traffic sent to localhost:3389 on traveler** gets encrypted and pushed through the SSH connection to jump
3. **Jump receives it and forwards it to 172.16.200.11:3389** (mgmt02)
4. **The response travels back the same way**

- `connor-jump@10.0.17.118` = SSH to jump through edge01's WAN IP
- `-i C:\Users\champuser\.ssh\jump_key` = Use your SSH key

## RDP through tunnel

**Open Remote Desktop Connection:**

Connect to:
localhost

(make sure you're logged out of the mgmt02 box)