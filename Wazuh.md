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


