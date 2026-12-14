# **OpenVAS Vulnerability Assessment: Metasploitable 2**



## 📌 **Project Overview**

This project documents an end-to-end vulnerability assessment conducted on a Metasploitable 2 (Vulnerable Target) virtual machine using OpenVAS (Greenbone Vulnerability Management) from a Kali Linux host. The objective is to identify critical security flaws, analyze Common Vulnerabilities and Exposures (CVEs) using CVSS v3 scoring, and outline actionable remediation strategies.

The objective is to identify security vulnerabilities such as outdated applications, misconfigurations, and known CVEs. Analyze their impacts, and provide practical strategies to fix them.


## 📁 Repository Structure

```text
openvas-metasploitable2-assessment/
├── reports/
│   └── OpenVAS_Full_Report.pdf
├── screenshots/
│   ├── 01_dashboards.png
│   ├── 02_results.png
│   ├── 03_targets.png
│   ├── 04_vulnerability_01.png   # TWiki Command Execution Vulnerabilities
│   ├── 05_vulnerability_02.png   # The rexec service is running
│   ├── 06_vulnerability_03.png   # DistCC Remote Code Execution
│   ├── 07_vulnerability_04.png   # PostgreSQL Default / Weak Credentials
│   ├── 08_vulnerability_05.png   # VNC Server Unencrypted / Weak Auth
│   └── 09_cve_01.png             # Detailed view of critical findings
└── README.md
```


## 🛠️ **Assessments**

1) Environment Setup: Configured Kali Linux and Metasploitable 2 on an isolated virtual network.        
2) Feed Synchronization: Up-to date Greenbone NVT, SCAP, and CERT vulnerability feeds.      
3) Target & Task Creation: Added the Metasploitable 2 IP address under Configuration > Targets and launched a Full and Fast scan under Scans > Tasks.       
4) Analysis & Reporting: Prioritized findings by CVSS severity, validated key vulnerabilities, and exported the report as a PDF.        


## ⚙️ **Lab Environment & Architecture**

• Attacker Machine: Kali Linux      
• Vulnerable Target: Metasploitable2        
• Network Setup: Configured on the same virtual network (Bridged Adapter)       
• Scanner: OpenVAS used for vulnerability scanning      


## 📊 **Key Findings & Remediation Summary**

| Vulnerability Name | CVE ID | Port / Service | CVSS Score | Severity | Recommended Remediation |
|---|---|---|---:|---|---|
| TWiki < 4.2.4 Multiple XSS / Command Execution Vulnerabilities | CVE-2008-5305 | 80/tcp (HTTP) | 10.0 | Critical | Update to version 4.2.4 or later. |
| The rexec service is running | CVE-1999-0618 | 512/tcp (rexec) | 10.0 | Critical | Disable the rexec service and use alternatives like SSH instead. |
| DistCC Remote Code Execution | CVE-2004-2687 | 3632/tcp (DistCC) | 9.3 | High | Restrict DistCC access to trusted internal IPs or disable the service. |
| PostgreSQL Default / Weak Credentials | CVE-2007-3280 | 5432/tcp (PostgreSQL) | 9.0 | High | Enforce strong, unique passwords and restrict remote database logins. |
| VNC Server Unencrypted / Weak Auth | CVE-2006-2369 | 5900/tcp (VNC) | 7.5 | High | Tunnel VNC traffic over SSH and enforce strong authentication. |


## 📊 **Findings Summary**

| Category | Details | Severity |
|---|---|---|
| Total Vulnerabilities | 160+ identified | Mixed |
| Critical Issues | Backdoors, Default Credentials | Critical |
| High Issues | RCE & File Disclosure | High |
| Medium Issues | Weak encryption, outdated services | Medium |


## ⚠️ **Impact**

The identified vulnerabilities can allow:

• Attackers can steal cookie-based authentication credentials.      
• Execution of shell commands on a remote computer.     
• Malicious Client can execute arbitrary commands on the server.        
• Easy server access using weak credentials.        
• Attacker can uncover sensitive data by sniffing traffic to the VNC server.        


## 🧯 **Remediation Recommendations**

1) Upgrade TWiki or remove the legacy web application if unused, and remove the web directory and disable its Apache configuration.     
2) Disable rexec immediately and rely exclusively on SSH and block port 512/tcp at the host firewall.       
3) Disable the distcc daemon, or bind it strictly to trusted subnet IPs.        
4) Change the postgres database superuser password to a strong passphrase and restrict remote connections in postgresql.conf so it only listens locally.        
5) Set a strong VNC password, bind VNC to localhost, and tunnel sessions over SSH.      



## 📸 **Screenshots**

### OpenVAS Dashboard
![OpenVAS Dashboard](screenshots/01_dashboards.png)

### Scan Results Overview
![Scan Results Overview](screenshots/02_results.png)

### Target Configuration
![Target Configuration](screenshots/03_targets.png)

### Vulnerability Summary
![Vulnerability Summary](screenshots/04_vulnerability_01.png)
![Vulnerability Summary](screenshots/05_vulnerability_02.png)
![Vulnerability Summary](screenshots/06_vulnerability_03.png)
![Vulnerability Summary](screenshots/07_vulnerability_04.png)
![Vulnerability Summary](screenshots/08_vulnerability_05.png)

### CVE Details
![CVE Details](screenshots/09_cve_01.png)


## 🧠 **Skills Demonstrated**

Vulnerability Assessment        
CVE Analysis        
Risk Classification (CVSS)      
Network Security        
Security Documentation      


## 💼 **Resume Description**

**Vulnerability Assessment Project**

• Performed vulnerability scanning using OpenVAS on a lab environment       
• Identified critical and medium-risk vulnerabilities and mapped them to CVEs       
• Analyzed affected services and documented remediation strategies      


## 📌 **Conclusion**

This project demonstrates how vulnerability scanning tools like OpenVAS can identify critical security risks. The findings emphasize the importance of patch management, secure configurations, continuous and automated monitoring.
