# 👋 Juan Merino Garrido | Software Engineer & Cybersecurity Researcher

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Juan%20Merino%20Garrido-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/juan-merino-garrido-14415a185)
[![Email](https://img.shields.io/badge/Email-mergarju05%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mergarju05@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-@juaanmgg-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/juaanmgg)

**4th Year Software Engineering Student** | **University of Valladolid (UVa)**  
Focusing on **Cibersecurity** • **Cloud Security & DevSecOps** • **Autonomous Defensive Systems**

</div>

---

## 🎯 About Me

I am a Software Engineering student bridging the gap between **Software Architecture**, **Cloud Security / DevSecOps**, and **Offensive Security (Red Team)**. My software engineering foundation gives me a decisive operational edge: **I know how systems, APIs, and cloud infrastructures are architected, allowing me to understand precisely how they break — and how to engineer resilient defenses.**

Whether auditing enterprise networks (Active Directory, Windows/Linux), developing production-grade security tooling, or finding infrastructure misconfigurations across AWS and Azure, I prioritize code quality, root-cause analysis, and security by design.

### 🛡️ Core Competencies:
- **Cloud Security & DevSecOps:** Cloud Security Posture Management (CSPM), multi-cloud misconfiguration auditing (AWS/Azure), CI/CD security quality gates, and least-privilege containerization.
- **Offensive Security & Active Directory:** Kerberos enumeration & abuse (AS-REP Roasting, DCSync, Pass-the-Hash), post-exploitation, Linux/Windows privilege escalation (SUID, Sudo bypasses, Token Impersonation), and protocol analysis (SMB, RPC).
- **Defensive Engineering & Blue Team:** Log analysis, threat classification, IP whitelisting, SQLite-backed threat tracking, and firewall response with simulation-by-default and automatic TTL rollback.
- **AppSec:** Local detection of exposed secrets, Supabase service-role keys, and database tables missing Row Level Security, with actionable remediation guidance.

---

## 🏆 Featured Projects

### 1. 🔐 [SupaSafe](https://github.com/juaanmgg/supasafe)
**AppSec • Local Security Scanner • Supabase • Node.js 22+ • SARIF**

*A local security scanner for apps built with AI coding tools that detects exposed API keys and secrets, Supabase service-role keys, and migration tables without Row Level Security.*

* **Easy to run:** Scan a project with `npx supasafe` without installing or running the target app.
* **Actionable RLS coverage:** Flags tables referenced by Supabase types but missing from migrations, and provides a read-only SQL check for RLS status and policies.
* **Remediation and CI:** Findings include explanations, step-by-step remediation, and ready-to-paste fix prompts; text, JSON, and SARIF output supports CI quality gates.

---

### 2. ☁️ [CloudTriage — Multi-Cloud Lightweight CSPM](https://github.com/juaanmgg/cloudtriage)
**DevSecOps • Cloud Security • AWS • Azure • Python 3.11+ • Docker**

*A multi-cloud posture auditor for AWS and Azure, with reports and CI-friendly failure thresholds for continuous infrastructure reviews.*

* **Multi-Cloud Auditing Engine:**
  - **AWS:** Checks root and console-user MFA, public SSH/RDP exposure, effective S3 public access controls, and multi-region CloudTrail management-event logging.
  - **Azure:** Detects storage accounts and Blob containers that allow anonymous public access.
* **DevSecOps Ready:** Produces CSV, JSON, and PDF reports, with severity and audit-error thresholds for CI/CD.
* **Packaging:** Containerized with Docker and supports scheduled infrastructure scans.

---

### 3. 🛡️ [HawkSift](https://github.com/juaanmgg/hawksift)
**Blue Team • Python 3.10+ • Groq / Local LLMs • SQLite • Windows/Linux**

*A SOC log analyzer that groups suspicious activity by IP and classifies threats with Groq, local OpenAI-compatible LLMs, or a no-LLM heuristic engine.*

* **Log and threat workflow:** Handles syslog, SSH, Apache, and Nginx logs, including 403/404 events; validates IPv4/IPv6 results against a configurable IP/CIDR whitelist.
* **Controlled response:** Runs in simulation mode by default. Firewall changes require the explicit `--auto-block` flag; supports `ufw` on Linux and `netsh` on Windows.
* **Persistence and rollback:** Stores threat state in SQLite and automatically removes firewall blocks when their TTL expires.

---

### 4. 📓 [TryHackMe Writeups & Cybersecurity Notes](https://github.com/juaanmgg/cybersecurity-notes)
**Penetration Testing • Active Directory • Privilege Escalation • eJPTv2 Methodologies**  
*An active collection of 14 TryHackMe machine writeups documenting practical methodology with an eJPTv2 focus.*

* **Focus Areas:** Linux, Windows, and Active Directory enumeration, initial access, and privilege escalation.
* **Balanced Perspective:** Writeups explain the underlying vulnerability and include a Blue Team section on detection and hardening.

---

## 💻 Technical Arsenal

<div align="center">

### Cloud Security & Infrastructure
![AWS](https://img.shields.io/badge/Amazon_AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoft-azure&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Capabilities_Hardened-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-Security-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Kernel_&_CLI-FCC624?style=for-the-badge&logo=linux&logoColor=black)

### Offensive Security & Penetration Testing
![Nmap](https://img.shields.io/badge/Nmap-4B7399?style=for-the-badge)
![Burp%20Suite](https://img.shields.io/badge/Burp%20Suite-FF6633?style=for-the-badge)
![Metasploit](https://img.shields.io/badge/Metasploit-EC1C24?style=for-the-badge)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Impacket](https://img.shields.io/badge/Impacket-Active_Directory-0078D6?style=for-the-badge)
![Hashcat](https://img.shields.io/badge/Hashcat-Cracking-black?style=for-the-badge)

### Software Engineering & DevSecOps
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-22%2B-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-v2_Models-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest->80%25_Coverage-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI/CD_Gate-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-WAL_Mode-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Ruff](https://img.shields.io/badge/Ruff-Fast_Linter-D7FF64?style=for-the-badge&logo=ruff&logoColor=black)

</div>

---

## 🔬 Current Focus

| **Domain** | **Initiative** | **Technical Details** |
|:---|:---|:---|
| 🔐 **Application Security** | SupaSafe | Local scanner for exposed secrets and Supabase admin keys; flags RLS coverage gaps and provides a read-only SQL check, SARIF output, and remediation prompts. |
| ☁️ **Cloud Security (CSPM)** | CloudTriage | AWS/Azure posture auditor covering IAM, network exposure, S3, CloudTrail, and public Azure storage, with CI thresholds and PDF/JSON reporting. |
| 🛡️ **Blue Team & SecOps** | HawkSift | Sequential log-analysis pipeline with Groq, local LLM, or heuristic classification, SQLite tracking, and opt-in firewall blocks with TTL rollback. |
| 🏢 **Active Directory Auditing** | Practical Compromise Labs | Deepening research into Kerberos delegation attacks, bloodhound analysis, and privilege escalation mechanics. |

---

## 🎓 Education & Certifications

- 🎓 **B.Sc. in Software Engineering** — University of Valladolid (UVa) *(Final Year)*
  - Core Focus: Software Architecture, Clean Code, Network Fundamentals, and Distributed Systems.

---

## 💬 Engineering & Security Philosophy

> *"The most lethal penetration tester is one who understands how software is engineered; the most effective defensive architect is one who knows exactly how systems are compromised."*

* 🛠️ **Build to Understand:** Developing production-grade tools provides deeper insight into security flaws than merely running third-party scanners.
* 📝 **Root-Cause Documentation:** A vulnerability report is incomplete without demonstrating the underlying logic flaw or architecture misconfiguration.
* 🔐 **Security by Design:** Security should not be an afterthought; it must be enforced through typed contracts, container restrictions, and automated quality gates.

---

## 📬 Let's Connect!

I am actively seeking **Internship / Junior opportunities** in **Cloud Security / DevSecOps**, **Cybersecurity (Red Team / Pentesting)**, or **SOC / Incident Response (Blue Team)**.

- 💼 **LinkedIn:** [Juan Merino Garrido](https://www.linkedin.com/in/juan-merino-garrido-14415a185)
- 📧 **Email:** [mergarju05@gmail.com](mailto:mergarju05@gmail.com)

<div align="center">

**Open to relocation & remote opportunities • Ready to deliver technical impact from Day 1**

</div>
