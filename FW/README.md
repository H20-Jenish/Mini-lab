# 🔥 pfSense Firewall — Configuration Screenshots

## What's in This Folder

This folder documents the **pfSense firewall setup** used to segment and secure the Mini-Detection Lab. All screenshots below are captured directly from the pfSense web GUI and show the actual rules, aliases, and port configurations in place.

---

## 📸 Screenshots Guide

### Host IP Aliases
![Host IP Aliases](Images/image.png)
This screenshot shows how IP aliases are configured in pfSense. Aliases map friendly names to specific IP addresses across all zones, making rule creation and management much simpler.

-----

### Host Open Ports
![Host Open Ports](Images/image-2.png)
Port scan results displayed in pfSense. Each row lists a target host and the ports detected as open. This helps verify which services are reachable from different network segments.

----

### Detail SSH Ports Configuration
![Detail SSH Ports Configuration](Images/image-7.png)
pfSense port forwarding rules for SSH. Each rule maps a unique external port on the firewall to the internal SSH port of a specific host, enabling secure remote access without exposing standard port 22.

----

### Rules for AD_ZONE Interface
![Rules for AD_ZONE Interface](Images/image-3.png)
Firewall rules applied to the ADMIN_ZONE interface. These rules control what traffic is allowed into the administrative network, typically permitting management access while blocking unnecessary inbound connections.

-----

### Rules for DMZ_ZONE Interface
![Rules for DMZ_ZONE Interface](Images/image-4.png)
Firewall rules for the DMZ_ZONE interface. The DMZ is the most exposed segment, so these rules are configured to allow only specific services (HTTP, FTP, etc.) while blocking direct access to internal zones.

----

### Rules for SOC_ZONE Interface
![Rules for SOC_ZONE Interface](Images/image-6.png)
Firewall rules applied to the SOC_ZONE interface. These rules restrict traffic to and from the security monitoring zone, ensuring Wazuh can collect logs while preventing unauthorized access.

---

## 🧠 How It Works

The pfSense firewall sits between all network segments and enforces traffic policies at the interface level. Each interface (WAN, ADMIN_ZONE, DMZ_ZONE, SOC_ZONE) has its own set of rules that determine:

- Which traffic is **allowed** in and out
- Which traffic is **blocked** by default (pfSense defaults to deny)
- How services are **port-forwarded** to internal hosts
- Which **aliases** and **groups** are used to simplify rule management

The screenshots above represent the actual rule sets and configuration as they exist in this lab environment. They can be used as a reference when reproducing the setup or troubleshooting connectivity issues.

