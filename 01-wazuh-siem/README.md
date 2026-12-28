# Wazuh SIEM Home Lab
 
A working SIEM on a 4 GB laptop. An old HP Pavilion runs the Wazuh server and a Raspberry Pi 4 reports to it as an agent. A Kali VM generates SSH password-guessing attacks, and Wazuh detects and classifies them.
 
![Agent](https://img.shields.io/badge/agent-active-brightgreen) ![API](https://img.shields.io/badge/API-online-brightgreen) ![Wazuh](https://img.shields.io/badge/Wazuh-4.14.12-blue) ![MITRE](https://img.shields.io/badge/MITRE-T1110.001-orange)
 
## Summary
 
- Built a Wazuh 4.14.12 server on a 4 GB RAM laptop (below the recommended minimum) and kept it stable.
- Enrolled a Raspberry Pi 4 as an agent.
- Attacked the Pi over SSH from a Kali VM with three sets of failed logins and found the alerts in Wazuh: rule 5710 (non-existent user) and rule 5503 (PAM login failed), mapped to MITRE ATT&CK T1110.001 (Password Guessing) and T1021.004 (SSH).
- Fixed six real problems along the way, from a blocked installer to a CPU-starved server (see [Issues faced](#issues-faced)).
 
## Contents
 
1. [Goal](#goal)
2. [Network diagram](#network-diagram)
3. [Addressing, routing and ports](#addressing-routing-and-ports)
4. [Detection path](#detection-path)
5. [Hardware and software](#hardware-and-software)
6. [Build steps](#build-steps)
7. [Attack and detection: SSH password guessing](#attack-and-detection-ssh-password-guessing)
8. [Issues faced](#issues-faced)
9. [Verification](#verification)
10. [Security notes](#security-notes)
11. [Next](#next)
 
## Goal
 
Build a working SIEM on low-spec hardware, then use it to detect real attacks from my own lab.
 
A SIEM collects logs from many machines in one place, checks them against detection rules and raises alerts. The server here is a 2013-era laptop with 4 GB of RAM, which is below Wazuh's recommended minimum, so a large part of the project was making it run reliably.
 
## Network diagram
 
Everything sits on one flat home network, `192.168.1.0/24`, behind a Wi-Fi router. The unmanaged switch is not used.
 
```mermaid
flowchart TB
    NET(("Internet"))
    RT["Wi-Fi router<br/>192.168.1.1<br/>gateway, DNS, DHCP"]
    NET --- RT
 
    subgraph LAN["Home LAN 192.168.1.0/24"]
        direction TB
        HP["HP Pavilion 15 - Wazuh server<br/>Ubuntu Server 24.04<br/>wlo1: 192.168.1.100 static<br/>eno1: DHCP, no cable"]
        PI["Raspberry Pi 4 - agent rasp4<br/>Raspberry Pi OS, Debian 13<br/>192.168.1.108"]
        subgraph PCH["Work PC"]
            BR["Browser"]
            KALI["Kali VM, VMware bridged<br/>192.168.1.106"]
        end
    end
 
    RT --- HP
    RT --- PI
    RT --- PCH
    PI -- "agent events, TCP 1514" --> HP
    BR -- "dashboard, HTTPS 443" --> HP
    KALI -. "attack: failed SSH logins, TCP 22" .-> PI
```
 
Plain-text version of the same layout:
 
```
                          Internet
                              |
                     Wi-Fi router 192.168.1.1
                     (gateway / DNS / DHCP)
                              |
      +-----------------------+------------------------+
      |                       |                        |
 HP Pavilion 15          Raspberry Pi 4            Work PC
 Wazuh server            Wazuh agent "rasp4"       - Browser
 192.168.1.100           192.168.1.108             - Kali VM (VMware, bridged)
 (wlo1, static)                                      192.168.1.106
      ^                       ^                        |
      |---- TCP 1514 ---------+                        |
      |---- HTTPS 443 (dashboard) ---------------------+
                              ^------ SSH attack (TCP 22) from Kali
```
 
## Addressing, routing and ports
 
### Addresses
 
| Device | Interface | Address | How it is set |
|---|---|---|---|
| Router | LAN | `192.168.1.1` | Gateway, DNS and DHCP server |
| HP server | `wlo1` (Wi-Fi) | `192.168.1.100/24` | Static in Netplan, plus a DHCP reservation in the router |
| HP server | `eno1` (Ethernet) | DHCP | Marked `optional`, no cable normally attached |
| Raspberry Pi 4 | Wi-Fi | `192.168.1.108` | DHCP reservation in the router |
| Kali VM | `eth0` | `192.168.1.106` | DHCP, VMware bridged adapter |
 
### Routing and DNS on the server
 
All traffic leaves through the router. The server has one connected route and one default route:
 
```
192.168.1.0/24 dev wlo1 proto kernel scope link src 192.168.1.100
default via 192.168.1.1 dev wlo1 proto static
```
 
DNS servers: `192.168.1.1`, `1.1.1.1`, `8.8.8.8`.
 
The `proto static` on the default route confirmed that the Netplan file was being read.
 
### Ports
 
| Port | Protocol | From | To | Purpose |
|---|---|---|---|---|
| 1514 | TCP | Pi agent | HP | Event stream to the manager |
| 1515 | TCP | Pi agent | HP | Agent enrolment |
| 443 | TCP | Browser | HP | Wazuh dashboard (self-signed certificate) |
| 55000 | TCP | Dashboard | Manager API | Used on the HP itself (`127.0.0.1`) |
| 22 | TCP | Kali VM | Pi | SSH, target of the attack |
 
## Detection path
 
How a failed SSH login becomes an alert:
 
```mermaid
sequenceDiagram
    participant K as Kali VM
    participant P as Pi (sshd)
    participant A as Wazuh agent
    participant M as Manager (HP)
    participant I as Indexer
    participant D as Dashboard
    K->>P: ssh user@192.168.1.108 (wrong password)
    P->>P: sshd logs "Failed password" (systemd journal)
    A->>P: logcollector reads the new journal entry
    A->>M: sends the event (TCP 1514)
    M->>M: decodes the event and matches a rule
    M->>I: stores the alert
    D->>I: search in Threat Hunting
```
 
## Hardware and software
 
| Device | Specs | Software |
|---|---|---|
| HP Pavilion 15 | i5-4200U, 4 GB RAM | Ubuntu Server 24.04, Wazuh server 4.14.12 (manager, indexer, dashboard) |
| Raspberry Pi 4 | Booted from a USB drive | Raspberry Pi OS (Debian 13), Wazuh agent 4.14.12 |
| Work PC | Control desk | Browser, GitHub Desktop, VMware with a Kali VM |
 
## Build steps
 
### 1. Install Ubuntu Server and set a static IP
 
Netplan on the Wi-Fi interface (placeholders shown, never commit real credentials):
 
```yaml
network:
  version: 2
  ethernets:
    eno1:
      dhcp4: true
      optional: true
  wifis:
    wlo1:
      dhcp4: no
      addresses:
        - 192.168.1.100/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [192.168.1.1, 1.1.1.1, 8.8.8.8]
      access-points:
        "YOUR_WIFI_NAME":
          password: "YOUR_WIFI_PASSWORD"
```
 
```bash
sudo chmod 600 /etc/netplan/00-installer-config.yaml
sudo netplan try   # rolls back after 120 s if the connection is lost
```
 
Keep the server running with the lid closed by setting `HandleLidSwitch=ignore` in `/etc/systemd/logind.conf`.
 
### 2. Install Wazuh all-in-one with the hardware check skipped
 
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
sudo WAZUH_MANAGER="192.168.1.100" apt-get install wazuh-agent
sudo systemctl daemon-reload
sudo systemctl enable --now wazuh-agent
```
 
### 5. Reserve addresses in the router
 
In the router's DHCP settings, bind the server's Wi-Fi MAC to `192.168.1.100` and the Pi's MAC to `192.168.1.108`, so the addresses never change.
 
## Attack and detection: SSH password guessing
 
### Scenario
 
From the Kali VM (`192.168.1.106`), I guessed SSH passwords against the Pi (`192.168.1.108`) using usernames that do not exist on it. This is a simple, noisy password-guessing attack (MITRE ATT&CK T1110.001). The goal was to see what Wazuh records, how it classifies the events and what it does not flag. The target is my own device on my own network.
 
### The attack
 
Three runs of the same loop with a different username each time. Each `ssh` call allows three password prompts, so one run is up to 18 wrong passwords.
 
```bash
for i in 1 2 3 4 5 6; do ssh wronguser@192.168.1.108; done
for i in 1 2 3 4 5 6; do ssh readall@192.168.1.108; done
for i in 1 2 3 4 5 6; do ssh server@192.168.1.108; done
```
 
| Run | Username | Exists on the Pi | Result |
|---|---|---|---|
| 1 | `wronguser` | No | `Permission denied (publickey,password)` after three prompts per call |
| 2 | `readall` | No | Same, plus one `Connection closed by 192.168.1.108 port 22` |
| 3 | `server` | No | `Permission denied, please try again` |
 
The Kali terminal, start of the first run:
 
![Kali terminal, first run](images/Kali.png)
 
The Kali terminal, all three runs:
 
![Kali terminal, all runs](images/Kali-attack.png)
 
### What Wazuh recorded
 
The Threat Hunting **Events** view, filtered to the test window. The alerts from `rasp4` are all level 5. Rule 5710 is "sshd: Attempt to login using a non-existent user" and rule 5503 is "PAM: User login failed". Below them, the server's own events are visible too.
 
![Threat Hunting events](images/Threat-hunting-events.png)
 
| Rule ID | Description | Level | Agent |
|---|---|---|---|
| 5710 | sshd: Attempt to login using a non-existent user | 5 | rasp4 |
| 5503 | PAM: User login failed | 5 | rasp4 |
 
### One alert in detail
 
Opening an alert shows exactly how Wazuh understood the event:
 
![Alert document details](images/Alert-Wazuh.png)
 
| Field | Value | Meaning |
|---|---|---|
| `agent.name` / `agent.ip` | `rasp4` / `192.168.1.108` | The victim |
| `data.srcip` | `192.168.1.106` | The attacker, my Kali VM |
| `data.srcuser` | `readall` | The username that was tried |
| `full_log` | `Failed password for invalid user readall from 192.168.1.106 port 56298 ssh2` | The raw sshd line |
| `decoder.name` | `sshd` | How the line was parsed |
| `location` | `journald` | The log source the agent used |
| `rule.id` / `rule.level` | `5710` / `5` | Which rule matched and its severity |
| `rule.groups` | `syslog, sshd, authentication_failed, invalid_login` | Rule categories |
| `rule.mitre.id` | `T1110.001`, `T1021.004` | ATT&CK techniques |
| `rule.mitre.tactic` | Credential Access, Lateral Movement | ATT&CK tactics |
| `rule.mitre.technique` | Password Guessing, SSH | ATT&CK technique names |
| `rule.firedtimes` | `2` | Times this rule had fired at that point |
 
The same alert also carries compliance tags (PCI DSS 10.2.4, 10.2.5, 10.6.1, NIST 800-53 AU.14, AC.7, AU.6, HIPAA 164.312.b, GDPR IV_35.7.d, IV_32.2, TSC CC6.1, CC6.8, CC7.2, CC7.3), which is how Wazuh maps one event to several frameworks.
 
### The dashboard view
 
The Threat Hunting dashboard for the last 24 hours. It shows 27 authentication failures, 55 authentication successes and 0 alerts of level 12 or above. The MITRE chart lists Password Guessing, SSH and Brute Force among the top techniques.
 
![Threat Hunting dashboard](images/Threat-hunting-dashboards.png)
 
### Findings
 
- **Detected:** every run produced alerts on `rasp4` with the attacker's address (`192.168.1.106`), the tried username, the matching rule and a MITRE ATT&CK mapping.
- **Two views of one failure:** sshd (rule 5710) and PAM (rule 5503) each report a failed login, so one attempt can appear as two different alerts.
- **No high-severity alert:** the events I captured are all level 5, and the dashboard shows nothing at level 12 or above. I did not see a brute-force correlation alert.
- **Time zones differ:** the Pi's own log line is stamped `10:06:10` (UTC), while the dashboard shows the same event at `18:06:11` (Perth time).
- **The server watched itself too:** Wazuh also raised alerts for `ubuntu-vinuka`, such as rule 533 ("Listened ports status changed") at 17:39, around the time I disabled Nextcloud and Wekan, and rules 5402, 5501 and 5502 for my `sudo` use and login sessions.
 
### Open questions and next experiments
 
- **Fewer alerts than attempts.** Up to 54 wrong passwords were typed, but the list shows far fewer alerts. I have not yet checked why. Possible reasons to test: sshd logs one "invalid user" line per connection rather than per password, and newer OpenSSH versions on Debian 13 can close connections from a source that keeps failing (I saw one `Connection closed` message).
- **No brute-force alert.** Wazuh's brute-force correlation rules need several matching events inside a short window. My manual loop, typing each password by hand, may stay below that threshold. Next test: a faster, automated attempt, and then check whether a higher-level rule fires.
- **A real user with a wrong password.** Compare the alerts for an existing account (for example `rasp4`) with the non-existent-user alerts above.
- **Server alert volume.** The dashboard shows `ubuntu-vinuka` producing roughly 3,000 alerts per 30-minute period, far more than `rasp4`. Next step: find the noisiest rules and tune them, since on a 4 GB server that volume costs CPU.
 
## Issues faced
 
| # | Issue | Root cause | Fix |
|---|---|---|---|
| 1 | Installer refused to run | 4 GB RAM check, reported slightly under 4 GB | `-i` flag, then a 1 GB indexer heap |
| 2 | `mkswap` said `/swapfile is mounted` | Ubuntu had already created swap | Reuse or resize the existing swap |
| 3 | Dashboard: Could not select any API entry | Manager API on port 55000 was not answering | Restart indexer, manager, dashboard in order |
| 4 | No internet after setting the static IP | YAML indentation errors in Netplan | Cable to get back in, fixed file, router reservations |
| 5 | No `/var/log/auth.log` on the Pi | Debian 13 logs SSH to the systemd journal | Installed `rsyslog`; alerts show the agent reads `journald` |
| 6 | Dashboard: Error getting the authorization token (timeout) | CPU overload from unrelated Nextcloud and Wekan snaps | Stop and disable both snaps |
 
### 1. The installer refused to run
 
- **Saw:** `ERROR: Your system does not meet the recommended minimum hardware requirements of 4Gb of RAM and 2 CPU cores.`
- **Why:** part of the 4 GB is reserved by the integrated graphics and kernel, so the laptop reports slightly less than 4 GB. The check is a safety margin, not a hard limit.
- **Fix:** re-run with `-i` to skip the check, then cap the indexer heap at 1 GB so the machine stays stable.
 
```bash
sudo bash ./wazuh-install.sh -a -i
```
 
### 2. `mkswap` said `/swapfile is mounted`
 
- **Saw:** `error: /swapfile is mounted; will not make swapspace`
- **Why:** Ubuntu Server had already created and activated a swap file during installation.
- **Fix:** check the existing swap with `swapon --show` and keep it, or run `swapoff`, resize and `swapon` again. The `/etc/fstab` line already exists, so do not add another.
 
### 3. Could not select any API entry
 
- **Saw:** the dashboard loaded, but the API connection table showed the default entry as Offline.
- **Why:** the dashboard was configured correctly (`127.0.0.1`, port 55000). The manager API behind it was not answering, which is a risk with this little memory.
- **Fix:** check the manager and the port, then restart the services in order. The entry then showed Online and the Pi showed Active.
 
```bash
sudo systemctl status wazuh-manager --no-pager
sudo ss -tlnp | grep 55000
sudo systemctl restart wazuh-indexer && sleep 60
sudo systemctl restart wazuh-manager && sleep 30
sudo systemctl restart wazuh-dashboard
```
 
### 4. No internet after setting the static IP
 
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
sudo journalctl -u netplan-wpa-wlo1 -n 20 --no-pager   # look for CTRL-EVENT-CONNECTED
ip a show wlo1
ping -c 3 1.1.1.1
```
 
### 5. No `/var/log/auth.log` on the Pi
 
- **Saw:** `ls: cannot access '/var/log/auth.log': No such file or directory` on the Pi, even though the agent showed Active.
- **Why:** newer Raspberry Pi OS (Debian 13) sends SSH logs to the systemd journal and does not install `rsyslog`, so `auth.log` is never written. The Wazuh agent reads `auth.log` by default, so I expected it to miss SSH events.
- **What I did:** installed `rsyslog` so the file exists, created it with one failed login, then restarted the agent.
 
```bash
sudo apt install rsyslog -y
sudo systemctl enable --now rsyslog
sudo systemctl restart ssh
sudo tail -n 5 /var/log/auth.log
sudo systemctl restart wazuh-agent
```
 
- **What I found:** the alerts in Wazuh show `location: journald`, so the agent collected the SSH events from the systemd journal. I did not test detection before installing `rsyslog`, so I cannot say it was required.
- **Lesson:** an alert's `location` field shows which log source it came from. Check where the data really comes from instead of assuming.
 
### 6. Dashboard: Error getting the authorization token
 
- **Saw:** `AxiosError: Error getting the authorization token. 3000 - Timeout executing API request`
- **Why:** all Wazuh services were running and port 55000 was listening, but the load average was 5.57 on a 4-thread CPU. `ps aux --sort=-%cpu` showed Wekan (FerretDB and Node) and Nextcloud (MySQL, Redis, Apache, PHP) using CPU and memory. They came from the optional snaps screen of the Ubuntu installer and are not part of this project.
- **Fix:** stop and disable the unused services so they do not start at boot.
 
```bash
sudo snap services
sudo snap stop --disable nextcloud wekan
uptime
free -h
```
 
Result:
 
| Measure | Before | After |
|---|---|---|
| Load average (1, 5, 15 min) | 5.57, 3.93, 3.16 | 1.05, 1.64, 2.39 |
| Memory used | 2.3 GiB | 2.0 GiB |
| Memory available | 1.0 GiB | 1.3 GiB |
 
![All Nextcloud and Wekan services disabled and inactive, load average 1.05](images/server-after-nextcloud-stop.png)
 
- **Lesson:** on a 4 GB machine every extra service counts. A server that runs a SIEM should run only what it needs.
 
## Verification
 
**Pi agent active:** agent `rasp4` (ID 001), version 4.14.12, status Active, OS Raspbian GNU/Linux 13, group default.
 
![Agent active](images/Agents.png)
 
**Manager API online:** host 127.0.0.1, port 55000, user wazuh-wui, version 4.14.12. The red "Error checking updates" only means the dashboard could not reach Wazuh's update service, and does not affect detection.
 
![API online](images/API-Connection.png)
 
## Security notes
 
- The lab is a flat home network. The Kali VM uses a bridged adapter, so it can reach every device. Attack traffic is aimed only at the Pi, and no scans are run against the rest of the network.
- The Wazuh API listens on all interfaces (`0.0.0.0:55000`). That is acceptable on a home LAN, but it should be restricted to localhost or firewalled before the server is used anywhere less trusted.
- The dashboard uses a self-signed certificate, so the browser shows a warning that is expected in a lab.
- Unused snaps (Nextcloud, Wekan) were disabled to reduce the attack surface as well as the load.
- Wi-Fi details, the Wazuh admin password and install archives are never committed. The Netplan example above uses placeholders.
 
## Next
 
- [x] SSH password-guessing test from Kali, with alerts found in Threat Hunting and mapped to MITRE ATT&CK
- [ ] Explain the gap between attempts and alerts, and trigger a higher-level brute-force alert with a faster, automated attempt
- [ ] Compare alerts for an existing user with a wrong password against the non-existent-user alerts
- [ ] Find and tune the noisiest rules on the server (about 3,000 alerts per 30 minutes)
- [ ] Windows and Ubuntu target VMs on an isolated internal network, with agents reporting to the HP
- [ ] At least five custom detection rules, for example a new admin user or suspicious PowerShell use
- [ ] Suricata and Pi-hole on the Pi, with logs forwarded to Wazuh
- [ ] Restrict the Wazuh API to localhost or a firewall rule
 
## Notes
 
Hardware: HP Pavilion 15 (i5-4200U, 4 GB RAM) and Raspberry Pi 4. Software: Ubuntu Server 24.04, Raspberry Pi OS, Wazuh 4.14.12.
 
