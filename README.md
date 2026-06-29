# 🛡️ Mini-Detection Lab

## 📖 Overview
This virtual environment is a purpose-built home laboratory designed for simulating cyberattacks, monitoring network traffic, and practicing Digital Forensics and Incident Response (DFIR). The lab utilizes a **pfSense** firewall to segment the network into distinct security zones, mirroring a real-world enterprise architecture.

## 🏗️ Network Architecture
The lab is centered around a **pfSense 2.8.1** router/firewall, which manages traffic between five distinct segments:

| Zone           | Description                       | Key Assets                                                              |
| :------------- | :-------------------------------- | :---------------------------------------------------------------------- |
| [**FIREWALL**](pfsense.md)  | Network perimeter & segmentation  | pfSense 2.8.1 (router, firewall, NAT)                                  |
| **WAN**        | External network (Internet)       | Kali Linux (Attacker)                                                   | |
| [**ADMIN_ZONE**](AD_ZONE.md) | Management & Administrative tasks | Windows 10 Pro (AD_WRK), Windows Server (AD_SRV)                        |
| [**DMZ_ZONE**](DMZ_ZONE.md)   | Public-facing services            | Windows IIS Server 2022 (`banking.rudrait.net`), VLPE (Vulnerable Labs) |
| [**SOC_ZONE**](SOC_ZONE.md)   | Security monitoring and IR tools  | Wazuh Server, DFIR-IRIS (theHive/Cassandra)                             |

---

## 💻 Component Breakdown

### 1. The Attacker (Kali Linux)
Located outside the network (connected via NAT), this machine simulates external threats attempting to breach the DMZ or pivot into the internal network.

### 2. The Targets
- **Windows IIS Server 2022**: A modern Windows target hosting an ASPX web application (`banking.rudrait.net`). Ideal for testing SQLi, XSS, and web-shell uploads.
- **VLPE (Vulnerable Labs)**: A dedicated host for various vulnerable web applications including DVWA, Mutillidae, WebGoat, bWAPP, Juice-Shop, and Wordpress.
- **Metasploitable 2**: A "low-hanging fruit" Linux target for practicing network exploitation and lateral movement.

### 3. The Defensive Stack (SOC_ZONE)
- **Wazuh 4.14.3**: Acts as the SIEM/XDR, collecting logs and monitoring host integrity across all zones.
- **theHive**: A professional-grade incident response platform used for case management and threat intelligence.
- **Integration**: Wazuh is configured to push alerts directly to IRIS, creating a seamless "Alert-to-Ticket" workflow.

---

## 🛠️ Key Capabilities
- **Traffic Analysis**: Monitor how pfSense handles traffic between different subnets.
- **Web App Security**: Test vulnerabilities on the custom `.aspx` banking application and the various labs on VLPE.
- **EDR/XDR Practice**: Install Wazuh agents on the Windows and Linux targets to detect real-time exploitation.
- **Incident Management**: Practice the full IR lifecycle by tracking investigations within DFIR-IRIS.

---

## 🔐 Access & Configuration Summary

### Gateway & Core Services
- **pfSense.FW.dome**: `192.168.86.132` (WAN-IP)
  - *Web Portal*: `10443`
  - *SSH*: `1022` (Key-based auth from AD_WRK)
- **AD_SRV**: `192.168.20.11`
  - *SSH*: `2020` (Key-based) | *RPC*: `135` | *SMB*: `445` | *LDAP*: `389`
- **AD_WRK (Management)**: `192.168.20.21`

### DMZ Services
- **IIS_SRV**: `192.168.50.11`
  - *SSH*: `2220` (Key-based) | *FTP*: `21` | *HTTP/S*: `80/443` (`banking.rudrait.arc`)
- **VLPE (Labs)**: `192.168.50.101`
  - *SSH*: `2121` (Key-based)
  - *Vulnerable Apps*: DVWA (`1335`), Mutillidae (`1336`), WebGoat (`1337`), bWAPP (`8080`), Juice-Shop (`3000`), Ninjas AppSec (`8899`), Wordpress (`8800`)

### SOC & IR
- **SOC-IR-SRV**: `192.168.130.11`
  - *SSH*: `2022` (Key-based) | *Wazuh Web Portal*: `8443` | *Shuffle Web Portal*: `3001/3443` | *Wazuh Ports*: `1514/1515, 55000`
- **SOC-IR-Hive**: `192.168.130.10`
  - *SSH*: `2021` (Key-based) | *theHive*: `9000`

### Database & Portals
- **theHive Portal**: `admin@thehive.local` / `J#nish2275`
- **Elasticsearch**: `elastic` / `I5-cNGQpVmz6JGk4LddK`
- **Cassandra (Admin)**: `cqlsh -u admin` / `J#nish2275`
