# 🧪 VLPE-SRV (Vulnerable Labs)

## 📖 Overview
VLPE-SRV is a dedicated laboratory host designed for safe, controlled exploitation practice. Running a curated collection of **intentionally vulnerable web applications**, this machine serves as the training ground for web application penetration testing, vulnerability assessment, and exploit development. It simulates a variety of real-world scenarios where legacy or poorly secured applications are deployed without proper patching.

## 🛠️ Vulnerable Applications & Ports

| Application      | Port  | Description                                                  |
| :--------------- | :---- | :----------------------------------------------------------- |
| DVWA             | `1335`| Damn Vulnerable Web App – SQLi, XSS, command injection      |
| Mutillidae       | `1336`| OWASP-backed vulnerable app – CSRF, file inclusion, more    |
| WebGoat          | `1337`| Java-based OWASP lab – session hijacking, SQLi, access control |
| bWAPP            | `8080`| Hundreds of web vulnerabilities – PHP/MySQL based            |
| Juice-Shop         | `3000`| Modern Node.js app – JWT flaws, XSS, SSRF, A01 breaches     |
| Ninjas AppSec    | `8899`| Capture-the-flag style vulnerabilities and security challenges|
| WordPress        | `8800`| CMS with known plugin/theme vulnerabilities for exploitation |

**Additional Service**:
| Service | Port  | Protocol | Notes                          |
| :------ | :---- | :------- | :----------------------------- |
| SSH     | `2121`| TCP      | Key-based authentication only  |

**IP Address**: `192.168.50.101`

## 🏗️ Role in Architecture
VLPE-SRV functions as the **dedicated testing environment** within the DMZ. It is isolated from production-critical systems like IIS-SRV and the internal domain controllers. Its primary purposes include:
- Providing realistic targets for offensive security training
- Simulating vulnerable third-party applications commonly found in enterprise environments
- Allowing safe exploitation of known CVEs without risking production assets
- Demonstrating the impact of unpatched software and misconfigured web applications

## 🔐 Security Context
VLPE-SRV represents the **most common entry point** in real-world cyberattacks. Organizations frequently deploy vulnerable applications without recognizing their risk, making this machine a critical simulation target for:
- **Initial Access**: Exploiting unpatched vulnerabilities to gain foothold
- **Privilege Escalation**: Leveraging application flaws to escalate to system/admin rights
- **Data Exfiltration**: Demonstrating how SQL injection and file inclusion can lead to data theft
- **Lateral Movement Preparation**: Using compromised vulnerable apps as staging grounds for internal network exploration

Understanding the attack lifecycle against VLPE-SRV builds foundational skills applicable to defending production web applications across any organization.
