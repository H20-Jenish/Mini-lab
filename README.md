# 🛡️ Mini-Detection Lab

## 📖 Overview
This virtual environment is a purpose-built for simulating cyberattacks, monitoring network traffic, and practicing Digital Forensics and Incident Response (DFIR). The lab utilizes a **pfSense** firewall to segment the network into distinct security zones, mirroring a real-world enterprise architecture.

## 🏗️ Network Architecture
The lab is centered around a **pfSense** router/firewall, which manages traffic between five distinct segments:

| Zone           | Description                       | Key Assets                                                              |
| :------------- | :-------------------------------- | :---------------------------------------------------------------------- |
| WAN                      | External network (Internet)       | Kali Linux (Attacker)                                    |
| FIREWALL    | Network perimeter & segmentation  | pfSense                                                  |
| ADMIN_ZONE  | Management & Administrative tasks | Windows 10 Pro (AD_WRK-01), Windows AD Server 2022 (AD-SRV)          |
| DMZ_ZONE  | Public-facing services            | Windows IIS Server 2022, VLPE (Vulnerable Web applications) |
| SOC_ZONE   | Security monitoring tools  | Wazuh (wazuh-siem)                     |

---

## 💻 Component Breakdown

### 1. The Attacker (Kali Linux)
Located outside the network (connected via NAT), this machine simulates external threats attempting to breach the DMZ or pivot into the internal network.

### 2. AD Management Zone (ADMIN_ZONE)
The administrative backbone of the lab, responsible for user management, domain authentication, and infrastructure governance:
- **Windows Server (AD_SRV)**: Active Directory Domain Controller managing users, groups, policies, and authentication.
- **Windows 10 Pro (AD-WRK-01)**: Admin`s workstation for managing the AD infrastructure and deploying configurations.

### 3. The Targets
- **Windows IIS Server 2022**: A modern Windows target hosting an ASPX web application. Ideal for testing SQLi, XSS, and web-shell uploads.
- **VLPE (Vulnerable Labs)**: A dedicated host for various vulnerable web applications including DVWA, Mutillidae, WebGoat, bWAPP, Juice-Shop, and Wordpress.

### 4. The Defensive Stack (SOC_ZONE)
- **Wazuh**: Acts as the SIEM/XDR, collecting logs and monitoring host integrity across all zones using open-source Wazuh Agent with centralized management via web portal.

---

## 🔐 Access & Configuration Summary

### Gateway & Core Services
- **pfSense**: `192.168.86.132` (WAN-IP)
  - *Web Portal*: `10443`
  - *SSH*: `1022` (Key-based auth from AD_WRK)
- **AD-SRV**: `192.168.20.11`
  - *SSH*: `2020` (Key-based) | *RPC*: `135` | *SMB*: `445` | *LDAP*: `389`
- **AD-WRK-01**: `192.168.20.25`
  - *Admin computer for management*
### DMZ Services
- **IIS-SRV**: `192.168.50.11`
  - *SSH*: `2220` (Key-based) | *FTP*: `21` | *HTTP/S*: `80/443` (`banking.rudrait.arc`)
- **VLPE (Labs)**: `192.168.50.101`
  - *SSH*: `2121` (Key-based)
  - *Vulnerable Apps*: DVWA (`1335`), Mutillidae (`1336`), WebGoat (`1337`), bWAPP (`8080`), Juice-Shop (`3000`), Ninjas AppSec (`8899`), Wordpress (`8800`)

### SOC & IR
- **wazuh-siem**: `192.168.130.11`
  - *SSH*: `2022` (Key-based) | *Wazuh Web Portal*: `443` | *Wazuh Ports*: `1514/1515/1517`

### Network Layout
![Layout](Labs_layout.svg)

