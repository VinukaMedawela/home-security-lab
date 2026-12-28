# Wazuh SIEM Home Lab

A working SIEM on a 4 GB laptop. An old HP Pavilion runs the Wazuh server and a Raspberry Pi 4 reports to it as an agent.

![Status](https://img.shields.io/badge/agent-active-brightgreen) ![Status](https://img.shields.io/badge/API-online-brightgreen) ![Wazuh](https://img.shields.io/badge/Wazuh-4.14.12-blue)

## Goal

Build a working SIEM on low-spec hardware, then use it to detect real attacks from my own lab.

A SIEM collects logs from many machines in one place, checks them against detection rules and raises alerts. The server here is a 2013-era laptop with 4 GB of RAM, which is below Wazuh's recommended minimum, so most of the work was making it run reliably.

## Architecture

```mermaid
flowchart LR
    PI["Raspberry Pi 4<br/>Wazuh agent"] -- "events TCP 1514<br/>enrolment TCP 1515" --> HP["HP Pavilion 15<br/>Wazuh server<br/>192.168.1.100"]
    PC["Work PC<br/>browser"] -- "dashboard HTTPS 443" --> HP
    HP --- RT["Wi-Fi router<br/>192.168.1.1"]
```

| Device | Role | Details |
|---|---|---|
| HP Pavilion 15 | Wazuh server | i5-4200U, 4 GB RAM, Ubuntu Server 24.04, static IP `192.168.1.100` on Wi-Fi (`wlo1`). Runs `wazuh-manager`, `wazuh-indexer` (1 GB heap) and `wazuh-dashboard`. Lid-close action set to ignore. |
| Raspberry Pi 4 | Agent | Raspberry Pi OS 64-bit booted from a USB drive. `wazuh-agent` 4.14.12 reports to the HP. |
| Work PC | Control desk | Opens the dashboard and SSHs into the other machines. No lab tools or targets run on it. |
| Wi-Fi router | Gateway and DNS | `192.168.1.1`. The unmanaged switch is not part of this setup. |

### How a log becomes an alert

1. **Collect:** the agent on the Pi reads system and authentication logs and watches files for changes.
2. **Send:** the agent forwards events to the manager on the HP over TCP 1514.
3. **Analyse:** the manager decodes each event and matches it against its rules. Matches become alerts with a severity level.
4. **Search:** the indexer stores alerts and the dashboard lets me search and filter them in a browser.

## Build steps

### 1. Install Ubuntu Server and set a static IP

Netplan on the Wi-Fi interface (placeholders shown, never commit real credentials):

```yaml
network:
  version: 2
  wifis:
    wlo1:
      dhcp4: no
      addresses:
        - 192.168.1.100/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [192.168.1.1, 1.1.1.1]
      access-points:
        "YOUR_WIFI_NAME":
          password: "YOUR_WIFI_PASSWORD"
```

```bash
sudo chmod 600 /etc/netplan/00-installer-config.yaml
sudo netplan try   # rolls back after 120 s if the connection is lost
```

### 2. Install Wazuh all-in-one with the hardware check skipped

The installer wants 4 GB of RAM and refuses to run on slightly less. The `-i` flag skips the check.

```bash
sudo apt install tmux -y
tmux
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash ./wazuh-install.sh -a -i
```

### 3. Cap the indexer heap at 1 GB

In `/etc/wazuh-indexer/jvm.options`, set min and max to the same value so the heap never resizes under memory pressure:

```
-Xms1024m
-Xmx1024m
```

```bash
sudo systemctl restart wazuh-indexer
```

### 4. Install the agent on the Pi and confirm it shows Active

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import && sudo chmod 644 /usr/share/keyrings/wazuh.gpg
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list
sudo apt-get update
sudo WAZUH_MANAGER="HP_IP" apt-get install wazuh-agent
sudo systemctl daemon-reload
sudo systemctl enable --now wazuh-agent
```

The dashboard **Agents** page lists the Pi as Active within a minute.

## Problems I solved

### The installer refused to run

- **Saw:** `ERROR: Your system does not meet the recommended minimum hardware requirements of 4Gb of RAM and 2 CPU cores.`
- **Why:** part of the 4 GB is reserved by the integrated graphics and kernel, so the laptop reports slightly less than 4 GB. The check is a safety margin, not a hard limit.
- **Fix:** re-run with `-i`, then cap the indexer heap so the machine stays stable.

### `mkswap` said `/swapfile is mounted`

- **Saw:** `error: /swapfile is mounted; will not make swapspace`
- **Why:** Ubuntu Server had already created and activated a swap file during installation.
- **Fix:** check the existing swap with `swapon --show` and keep it, or run `swapoff`, resize and `swapon` again. The `/etc/fstab` line already exists, so do not add another.

### Could not select any API entry

- **Saw:** the dashboard loaded, but the API connection table showed the default entry as Offline.
- **Why:** the dashboard was configured correctly (`127.0.0.1`, port 55000). The manager API behind it was not answering, which is a risk with this little memory.
- **Fix:** check the manager and port, then restart the services in order: indexer, manager, dashboard. The entry then showed Online and the Pi showed Active.

```bash
sudo systemctl status wazuh-manager --no-pager
sudo ss -tlnp | grep 55000
sudo systemctl restart wazuh-indexer && sleep 60
sudo systemctl restart wazuh-manager && sleep 30
sudo systemctl restart wazuh-dashboard
```

### No internet after setting the static IP

- **Saw:** `wlo1: <NO-CARRIER,...> state DOWN`, with no IP address and no connection.
- **Why:** the Netplan file had indentation mistakes. The settings were not nested under `wlo1`, `address` was misspelled (it must be `addresses`) and the list items had no space after the dash. Netplan ignored the Wi-Fi block, so the card never joined the network.
- **Fix:** I plugged in an Ethernet cable to get the server back online and corrected the file. Then I logged into the router and made DHCP reservations by MAC address, so the server and the Pi always receive the same IP addresses. The server's Ethernet port is set to DHCP (auto). Its Wi-Fi keeps the static address `192.168.1.100` in Netplan, which matches the reservation in the router.
- **Lesson:** YAML is whitespace-sensitive. One misplaced space can silently disable a whole block, so use `netplan try` (it rolls back on failure) and keep a way in, such as a cable.

Before (broken). The comments mark each mistake:

```yaml
wlo1:
dhcp4: no                  # not indented under wlo1
address:                   # misspelled, must be "addresses"
    -192.168.1.100/24      # no space after the dash
routes:                    # not indented under wlo1
    -to: default           # no space after the dash
    via: 192.168.1.1       # "via" must line up with "to"
```

After (fixed). Every setting is indented two spaces under `wlo1`:

```yaml
wlo1:
  dhcp4: no
  addresses:
    - 192.168.1.100/24
  routes:
    - to: default
      via: 192.168.1.1
```

```bash
sudo journalctl -u netplan-wpa-wlo1 -n 20 --no-pager
ip a show wlo1
ping -c 3 1.1.1.1
```

## Screenshots

**Pi agent active:** one agent, status Active, OS raspbian, group default.

![Agent active](images/agent-active.png)

**Manager API online:** host 127.0.0.1, port 55000, user wazuh-wui, version 4.14.12.

![API online](images/api-online.png)

## Next

- [ ] SSH brute-force detection: fail logins on purpose from a Kali VM against the Pi, find the alerts in Threat Hunting and map them to MITRE ATT&CK
- [ ] Windows and Ubuntu target VMs on an isolated VirtualBox internal network, with agents reporting to the HP
- [ ] At least five custom detection rules, for example a new admin user or suspicious PowerShell use
- [ ] Suricata and Pi-hole on the Pi, with logs forwarded to Wazuh

## Notes

Hardware: HP Pavilion 15 (i5-4200U, 4 GB RAM) and Raspberry Pi 4. Software: Ubuntu Server 24.04, Raspberry Pi OS, Wazuh 4.14.12. Credentials, Wi-Fi details and install archives are not part of this repository.
