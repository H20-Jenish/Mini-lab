# 💻 AD-WRK-01 — Administrative Workstation

## What's in This Folder

This folder documents the **administrative workstation** (`AD-WRK-01`) used by lab operators to manage the Active Directory infrastructure, deploy configurations, and coordinate attacks from within the internal network.

---

## 🔧 System Role

AD-WRK-01 is the **operator's console** for the entire lab. Unlike AD-SRV which handles identity and authentication, this machine is where all hands-on interaction with the domain occurs.

### Primary Functions

| Function | Description |
| :--- | :--- |
| **Domain Management** | Create, modify, and delete user accounts; manage group memberships and OUs |
| **Group Policy Editing** | Design and deploy security policies, software restrictions, and startup scripts |
| **Attack Simulation** | Run offensive tools from a compromised internal machine to test detection capabilities |
| **Credential Access** | Perform Pass-the-Hash, Golden Ticket, or Kerberoasting attacks post-compromise |
| **Lateral Movement** | Use administrative credentials to access other machines across zones |

### Access Information
- **IP Address**: `192.168.20.25`
- **Operating System**: Windows 10 Pro
- **Domain Membership**: Joined to `rudrait.arc` domain
- **Authentication**: Key-based SSH from external sources

---

## 🧠 Why It Matters

AD-WRK-01 represents the **gold standard attack position** — an already-compromised internal workstation with domain credentials. From here, an attacker has:

- **Internal network access** — No need to breach the firewall
- **Domain admin privileges** — Can modify any domain object or policy
- **Lateral movement capability** — Can authenticate to other machines using SMB, WinRM, or RDP
- **Persistence mechanisms** — Can create scheduled tasks, service accounts, or new admin users

This lab uses AD-WRK-01 to simulate post-exploitation scenarios and practice detecting internal threats that bypass perimeter defenses.

---

## 📝 Configuration Notes

- The machine is configured to allow SSH key-based authentication from pfSense for secure remote management
- Domain admin credentials stored locally can be harvested using tools like Mimikatz or secretsdump.py
- Group Policy Objects (GPOs) applied to this machine can be inspected to identify any security baselines in place
- All administrative actions should be monitored via Wazuh SIEM for anomaly detection