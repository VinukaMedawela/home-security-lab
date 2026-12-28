# \# Wazuh SIEM Home Lab

# 

# \## Goal

# Build a working SIEM on low-spec hardware.

# 

# \## Architecture

# \- HP Pavilion 15 (i5-4200U, 4 GB RAM): Ubuntu Server 24.04, Wazuh server

# \- Raspberry Pi 4: Raspberry Pi OS, Wazuh agent

# 

# \## Steps

# 1\. Installed Ubuntu Server and set a static IP with Netplan

# 2\. Installed Wazuh all-in-one (used the -i flag to bypass the 4 GB check)

# 3\. Capped the indexer heap at 1 GB

# 4\. Installed the agent on the Pi and confirmed it shows Active

# 

# \## Problems I solved

# \- Installer hardware check: used the -i flag

# \- "Could not select any API entry": the manager API was offline, restarted the services

# \- No internet after the static IP change: fixed YAML indentation in Netplan

# 

# \## Screenshots

# !\[Agent active](images/agent-active.png)

# !\[API online](images/api-online.png)

