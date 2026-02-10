# Lab

This lab sets up Wazuh as a modern replacement for the old syslog server that was retired in Lab 3. Instead of just collecting raw logs like the previous log server, Wazuh uses agents installed directly on each system to filter and send relevant security information back to the central Wazuh server. The lab walks through installing the all-in-one Wazuh server on the wazuh box in the MGMT network, accessing its web interface from mgmt01, and deploying the first Wazuh agent on web01 in the DMZ. Once the agent is running, it starts reporting security events like failed login attempts back to the Wazuh dashboard where you can search through them and investigate what's happening on that system. The agent-based approach provides much better visibility and analysis compared to basic syslog forwarding, though syslog remains useful for network devices that can't run agents.

## Wazuh Install

For a single node installation on [wazuh](https://documentation.wazuh.com/current/quickstart.html), run the following command on your Wazuh server

```bash
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i
```

> [!NOTE]
Takes a while for the wazuh install + setup. Near the end,  you should see something like:
“You can access the web interface https://<wazuh-dashboard-ip> 
User: admin 
Password: <a longish random password>  Make note of this!

<img width="638" height="50" alt="image" src="https://github.com/user-attachments/assets/f4d9dbda-e0f6-43f7-92cb-4187a4b9ec8a" />

### Wazuh Dashboard Access via mgmt01

<img width="802" height="579" alt="image" src="https://github.com/user-attachments/assets/f3703f1a-05f7-4fdc-ae8f-61ec0253e1a1" />

## Wazuh/OSSEC Agent on web01

A Wazuh agent is a lightweight program installed on a system that monitors security events, file changes, and system activity on that specific machine, then sends the relevant information to the Wazuh server for analysis. It's more efficient than syslog because it filters and processes data locally before forwarding it, so the server only gets important security information instead of every single log entry.

### Create a new group called linux

<img width="527" height="321" alt="image" src="https://github.com/user-attachments/assets/6a22a979-17b6-4886-9bed-d0a34cc563e0" />

<img width="776" height="245" alt="image" src="https://github.com/user-attachments/assets/8621908d-505a-471a-9568-0f22ba2191eb" />

### Deploy an Agent

<img width="686" height="299" alt="image" src="https://github.com/user-attachments/assets/10d80442-3e54-4e81-b441-748df0f699ef" />

#### Configurations

<img width="376" height="408" alt="image" src="https://github.com/user-attachments/assets/4b61be76-a1aa-4d50-91b5-38670ca0d8b8" /> 

### Agent Install on web01

**Prerequisite, install chkconfig**

```bash
sudo yum install chkconfig
```

<img width="560" height="359" alt="image" src="https://github.com/user-attachments/assets/089aa65c-1625-4a29-849e-b85e5883235b" />



