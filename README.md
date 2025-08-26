# Penetration Testing Report

## 🔹 Introduction
This project involved performing a penetration test on a vulnerable machine within a controlled lab environment.  
The objective was to simulate real-world attack scenarios by scanning for open ports, enumerating services, identifying vulnerabilities, and exploiting them to gain access.  

---

## 🔹 4️⃣ Recon & Scanning Results

**Commands used:**
```bash
nmap -sV -A 192.168.1.105
Open ports found:

21/tcp - FTP

23/tcp - Telnet

80/tcp - HTTP

139/tcp, 445/tcp - SMB

3306/tcp - MySQL

Services identified:

FTP (vsftpd)

Telnet

Apache HTTPD

Samba (SMB)

MySQL

📸 [Insert screenshots of Nmap scans here]

🔹 5️⃣ Enumeration
Tools used:

Nmap (service/version detection)

Enum4linux (SMB enumeration)

Telnet (manual banner grabbing)

MySQL client (manual login attempts)

Service banners & versions:

FTP: vsftpd

SMB: Samba (specific version identified)

Telnet: Provided system login prompt

HTTP: Apache HTTPD (with /webdav endpoint)

MySQL: Accessible with weak credentials

📸 [Insert enumeration screenshots here]

🔹 6️⃣ Vulnerability Identification
Vulnerabilities targeted:

FTP: Anonymous login allowed.

SMB: Vulnerable Samba version (exploitable).

Telnet: Weak access control, enabled plaintext login.

HTTP: WebDAV misconfiguration led to file upload.

MySQL: Weak credentials allowed login.

References:

CVE-2007-2447 (Samba remote code execution).

Known WebDAV upload exploitation methods.

🔹 7️⃣ Exploitation Summary
Exploits performed:

FTP – Logged in with anonymous access → accessed system files.

SMB – Exploited Samba CVE-2007-2447 using Metasploit → obtained remote shell.

Telnet – Connected and retrieved sensitive system information.

HTTP – Used Metasploit WebDAV module → gained meterpreter session.

MySQL – Gained access to the database shell via a weak password.

Tools/Modules used:

Metasploit Framework (msfconsole)

Manual client tools (ftp, telnet, mysql)

Outcome:

Multiple shells gained.

One meterpreter session established.

Database access obtained.

📸 [Insert exploitation screenshots here]

🔹 8️⃣ Conclusion
Successfully exploited multiple services (FTP, SMB, Telnet, HTTP, MySQL).

Achieved remote access and data exposure.

Risk level: Critical — system is highly vulnerable and easily compromised.

🔹 9️⃣ Reflection
Learnings:

How to perform service enumeration effectively.

How known CVEs can be chained for privilege escalation.

Importance of securing default services (FTP, Telnet, SMB, MySQL).

Challenges faced:

Some exploits failed due to connection issues.

Needed to try multiple approaches for persistence.

Improvements for next time:

Automate parts of enumeration with scripts.

Use password-cracking tools (Hydra, John) for deeper MySQL/Telnet testing.

Document screenshots in real-time to save reporting effort.
