# 🖥️ IIS-SRV (Web Server)

## 📖 Overview
IIS-SRV serves as the primary public-facing web application server within the DMZ, running **Windows IIS Server 2022**. It hosts a critical ASPX-based web application (`banking.rudrait.arc`) that simulates a real-world enterprise web service. This machine represents the outer boundary of the internal network and is frequently the initial target for web-based attacks.

## 🔧 Services & Configuration

| Service        | Port  | Protocol | Authentication / Notes                          |
| :------------- | :---- | :------- | :---------------------------------------------- |
| SSH            | `2220`| TCP      | Key-based authentication only                   |
| FTP            | `21`  | TCP      | File transfer service                           |
| HTTP           | `80`  | TCP      | Web traffic (redirects to HTTPS in production)  |
| HTTPS          | `443` | TCP      | Secure web traffic for banking application      |

**IP Address**: `192.168.50.11`

## 🏗️ Role in Architecture
IIS-SRV acts as the **DMZ gateway for web services**. Placed in a segregated network segment, it isolates public-facing applications from the internal admin and domain zones. The server handles:
- Hosting the ASPX banking application backend
- Processing incoming HTTP/HTTPS requests from external users
- Managing FTP file uploads and downloads
- Serving as a pivot point for attackers attempting to move from the WAN into the ADMIN_ZONE

## 🔐 Security Context
As a web server, IIS-SRV is exposed to a wide range of attack vectors:
- **SQL Injection (SQLi)**: Testing against ASPX database queries
- **Cross-Site Scripting (XSS)**: Injecting malicious scripts into web forms
- **Web Shell Uploads**: Uploading executable files for remote command execution
- **FTP Exploitation**: Exploiting weak credentials or misconfigured file transfer protocols

Compromising this server would grant an attacker a foothold in the DMZ, potentially enabling lateral movement toward the ADMIN_ZONE or SOC_ZONE through trusted network paths.
