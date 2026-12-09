# FUTURE_CS_01

# OWASP Juice Shop – Web Application Security Assessment

## 📌 Project Overview

This project focuses on performing a web application security assessment using OWASP ZAP (Zed Attack Proxy) and Nmap.

The assessment was conducted on the OWASP Juice Shop application in a local testing environment to identify potential security weaknesses and security misconfigurations.

## 🎯 Objectives

- Understand basic web application security testing.
- Identify open ports using Nmap.
- Explore web applications using OWASP ZAP.
- Perform passive security assessment.
- Identify potential security misconfigurations.
- Analyze security alerts and document findings.
- Provide security recommendations.

## 🛠️ Tools Used

| Tool | Version / Purpose |
|---|---|
| OWASP ZAP | 2.17.1 – Security Assessment |
| Nmap | 7.993 – Port Scanning |
| Docker Desktop | Application Deployment |
| OWASP Juice Shop | Vulnerable Test Application |
| Google Chrome | Web Browser |
| Windows | Operating System |

## 🌐 Target Application

- **Application:** OWASP Juice Shop
- **Target URL:** http://localhost:3000
- **Environment:** Localhost
- **Testing Type:** Passive Security Assessment
- **Assessment Date:** 09 December 2026

##🔍 Testing Methodology

Installed and configured Docker Desktop.

Deployed OWASP Juice Shop using Docker.

Verified the application at localhost:3000.

Performed Nmap port scanning.

Configured OWASP ZAP for manual exploration.

Browsed the application through the ZAP browser.

Performed passive security scanning.

Analyzed the generated security alerts.

Generated the OWASP ZAP security report.

Prepared the security assessment report.

📊 Nmap Scan Results

Command:

nmap -sV -p 3000 127.0.0.1

Observed Results:

Target IP: 127.0.0.1

Port: 3000/tcp

State: Open

Service identification: ppp? (inconclusive)

🛡️ OWASP ZAP Scan Results

Total Alerts Observed: 12

The assessment identified the following alerts:

Content Security Policy (CSP) Header Not Set

Cross-Domain Misconfiguration

Missing Anti-clickjacking Header

Session ID in URL Rewrite

Private IP Disclosure

Server Leaks Version Information

Strict-Transport-Security Header Not Set

Timestamp Disclosure – Unix

X-Content-Type-Options Header Missing

Content Security Policy Report-Only Header Found

Modern Web Application

Re-examine Cache-control Directives

These are scanner observations and require further verification. Not all alerts represent confirmed exploitable vulnerabilities.

💡 Security Recommendations

Implement appropriate HTTP security headers.

Configure Content Security Policy.

Enable anti-clickjacking protection.

Use secure session management.

Avoid unnecessary information disclosure.

Review cross-origin security configurations.

Enforce HTTPS in production environments.

Perform regular security assessments.

📁 Project Structure

future_cs-01/
│
├── README.md
│
├── Reports/
│   └── OWASP_ZAP_Security_Assessment_Report.pdf
│
└── Screenshots/
    ├── 01_Nmap_Scan.png
    ├── 02_Juice_Shop.png
    ├── 03_ZAP_Manual_Explore.png
    ├── 04_ZAP_Alerts.png
    ├── 05_Security_Finding.png
    └── 06_ZAP_Report.png

📝 Conclusion

This project provided practical experience in web application security assessment using Nmap and OWASP ZAP.

The assessment identified 12 security alerts and helped understand common web application security configuration issues.

It improved practical knowledge of security testing, alert analysis, and security documentation.

⚠️ Disclaimer

This assessment was conducted on a local OWASP Juice Shop lab environment for educational purposes only.

🔗 References

OWASP

OWASP ZAP

OWASP Juice Shop

Nmap

OWASP Top 10
