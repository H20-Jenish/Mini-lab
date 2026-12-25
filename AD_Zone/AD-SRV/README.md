# 🖥️ AD-SRV — Active Directory Domain Controller

## What's in This Folder

This folder documents the **Active Directory Domain Controller** (`AD-SRV`) that serves as the authentication and identity management backbone for the entire lab environment.

---

## 📸 Screenshots Guide

### Domain Controller Overview
![Domain Controller Overview](Images/image-1.png)

This screenshot captures the AD-SRV system showing the Active Directory setup. It displays the domain structure, organizational units (OUs), and the overall state of the directory services running on this Windows Server.

---

## 🔧 Service Details

### Running Services on AD-SRV

| Service | Port | Purpose |
| :--- | :--- | :--- |
| **Active Directory Domain Services** | `389 (LDAP)` | Directory authentication and user/group queries |
| **RPC Endpoint Mapper** | `135` | Enables communication between AD and clients |
| **SMB/File Sharing** | `445` | Allows domain members to access shared resources |
| **SSH** | `2020` | Secure remote management (key-based auth only) |

### System Role
AD-SRV is the **Single Point of Truth** for identity in the lab. It handles:

- **User Authentication** — All domain-joined machines validate credentials against this server
- **Group Policy Enforcement** — Configuration profiles and security policies are pushed from here
- **DNS Resolution** — Active Directory Integrated DNS helps machines locate domain resources
- **Computer Account Management** — Tracks which machines are joined to the domain

### Access Information
- **IP Address**: `192.168.20.11`
- **Domain**: `rudrait.arc`
- **Authentication**: Key-based SSH only — no password logins from external sources

---

## 🧠 Why It Matters

In a real-world attack scenario, compromising AD-SRV gives an attacker complete control over the domain. From here, they can:

- Create new admin accounts for persistent access
- Modify Group Policies to disable security controls
- Harvest credentials via Pass-the-Hash or Kerberoasting attacks
- Move laterally to any domain-joined machine

This lab uses AD-SRV to simulate those exact attack paths and practice detecting and responding to domain controller compromise.