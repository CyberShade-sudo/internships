
## 📑 Table of Contents
1. [Introduction](#introduction)
2. [Recon & Scanning Results](#recon--scanning-results)
3. [Enumeration](#5️⃣-enumeration)
4. [Vulnerability Identification](#6️⃣-vulnerability-identification)
5. [Exploitation Summary](#7️⃣-exploitation-summary)
6. [Conclusion](#8️⃣-conclusion)
7. [Reflection](#9️⃣-reflection)
8. [Screenshots](#screenshots)

---

## Introduction
This project demonstrates the exploitation of **Metasploitable2**, a deliberately vulnerable Linux virtual machine commonly used for penetration testing practice.  
The objective was to perform reconnaissance, enumeration, vulnerability identification, and exploitation of exposed services to gain system access and document the process.  

---

## Recon & Scanning Results
**Commands used:**  
```bash
nmap -sV -A -T4 192.168.1.105
Open ports found:

21 (FTP)

22 (SSH)

23 (Telnet)

80 (HTTP)

139, 445 (SMB)

3306 (MySQL)

Services identified:

ProFTPD 1.3.1

Apache 2.2.8

Samba smbd 3.0.20

MySQL 5.0.51a

📸 Screenshot of Nmap scan:

5️⃣ Enumeration
Tools used:

Enum4linux

Nikto

Gobuster

Manual service checks

Service banners and versions:

FTP: ProFTPD 1.3.1

SMB: Samba smbd 3.0.20

HTTP: Apache 2.2.8 (Ubuntu)

MySQL: MySQL 5.0.51a-3ubuntu5

📸 Example Screenshot:

6️⃣ Vulnerability Identification
Vulnerabilities targeted:

FTP Backdoor (CVE-2010-4221)

SMB Vulnerability (Samba 3.0.20 exploit)

Telnet weak authentication

HTTP WebDAV vulnerability

MySQL weak password authentication

7️⃣ Exploitation Summary
Exploits used & results:

FTP: Gained shell access through ProFTPD backdoor

SMB: Remote code execution via Samba exploit

Telnet: Weak credentials allowed login

HTTP: WebDAV exploit with Meterpreter session

MySQL: Logged into MySQL shell with weak credentials

📸 Screenshot of Meterpreter shell:

8️⃣ Conclusion
The engagement demonstrated multiple high-severity vulnerabilities in Metasploitable2.
Successful exploitation led to remote system access via several services.
Overall risk level: Critical.

9️⃣ Reflection
What I learned:

Importance of systematic enumeration

How misconfigured/weak services lead to complete compromise

Practical use of Metasploit and manual testing

Challenges faced:

Some exploits required adjusting payloads

Encountered SSL/TLS errors with MySQL before gaining access

Future improvements:

Automate enumeration with scripts

Perform privilege escalation to root for full control
