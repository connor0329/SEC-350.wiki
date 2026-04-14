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

<img width="515" height="665" alt="image" src="https://github.com/user-attachments/assets/f0e3024f-b359-4b5e-8845-e34dd66f61fd" />

#### MGMT interface

<img width="513" height="450" alt="image" src="https://github.com/user-attachments/assets/b95f409d-2585-4b84-9d70-1bfafb97fa6c" />


### Rename hostname

```bash
sudo hostnamectl set-hostname zeek-connor
```




