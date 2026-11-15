# 👋 Juan Merino Garrido | Software Engineer & Cybersecurity Researcher

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Juan%20Merino%20Garrido-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/juan-merino-garrido-14415a185)
[![Email](https://img.shields.io/badge/Email-mergarju05%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mergarju05@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-@juaanmgg-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/juaanmgg)

**4th Year Software Engineering Student** | **University of Valladolid (UVa)**  
Focusing on **Red Teaming (Active Directory)** • **Cloud Security & DevSecOps** • **Autonomous Defensive Systems**

</div>

---

## 🎯 About Me

I am a Software Engineering student bridging the gap between **Software Architecture**, **Cloud Security / DevSecOps**, and **Offensive Security (Red Team)**. My software engineering foundation gives me a decisive operational edge: **I know how systems, APIs, and cloud infrastructures are architected, allowing me to understand precisely how they break — and how to engineer resilient defenses.**

Whether auditing enterprise networks (Active Directory, Windows/Linux), developing production-grade security tooling, or finding infrastructure misconfigurations across AWS and Azure, I prioritize code quality, root-cause analysis, and security by design.

### 🛡️ Core Competencies:
- **Cloud Security & DevSecOps:** Cloud Security Posture Management (CSPM), multi-cloud misconfiguration auditing (AWS/Azure), CI/CD security quality gates, and least-privilege containerization.
- **Offensive Security & Active Directory:** Kerberos enumeration & abuse (AS-REP Roasting, DCSync, Pass-the-Hash), post-exploitation, Linux/Windows privilege escalation (SUID, Sudo bypasses, Token Impersonation), and protocol analysis (SMB, RPC).
- **Defensive Engineering & Blue Team:** Hexagonal Clean Architecture (Ports & Adapters), strict type safety (Pydantic v2, Mypy), resilient I/O (SQLite WAL, HTTPX TLS), and automated IPS/SOAR pipelines with dynamic firewall mitigations.
- **AppSec & AI Defense:** Mitigating **Indirect Prompt Injection** in LLMs via evidence sanitization, token budgeting, and local heuristic circuit-breakers.

---

## 🏆 Featured Projects

### 1. ☁️ [Multi-Cloud Lightweight CSPM](https://github.com/juaanmgg/Multi-Cloud-Lightweight-CSPM)
**DevSecOps • Cloud Security • AWS • Azure • Python CLI • Docker**  
*An automated Cloud Security Posture Management (CSPM) CLI tool designed to audit, detect, and report critical infrastructure misconfigurations across AWS and Azure environments.*

* **Multi-Cloud Auditing Engine:**
  - **AWS:** Detects IAM users without Multi-Factor Authentication (MFA), Security Groups with SSH (port 22) exposed to `0.0.0.0/0`, and S3 buckets with disabled Public Access Blocks.
  - **Azure:** Identifies storage accounts and Blob containers with public anonymous access enabled.
* **DevSecOps Ready:** Features `--fail-on-severity` exit codes (`0`, `1`, `2`) for native pipeline breaking in CI/CD, `--dry-run` credential validation, and multi-format exports (PDF, CSV, JSON).
* **Quality & Packaging:** Containerized with Docker, scheduled automated scans via GitHub Actions, and unit test coverage enforced at **>=85%** with `pytest`, `mypy`, and `ruff`.

---

### 2. 🛡️ [AI SOC Log Analyzer](https://github.com/juaanmgg/AI-SOC-Log-Analyzer)
**Blue Team / SOAR • Clean Architecture • Python 3.10+ • Pydantic v2 • Groq • Docker Hardening**  
*An enterprise-grade, autonomous IPS/SOAR engine that ingests authentication logs, classifies threats with LLM intelligence, and executes dynamic firewall mitigations with TTL rollback. Validated in production as an Azure Honeypot.*

* **Hexagonal Architecture (Ports & Adapters):** Decoupled domain models using **Pydantic v2**, generator-based log streaming (`LogTailer`), and interchangeable firewall strategies (`ufw` on Linux, `netsh` on Windows).
* **AppSec & AI Resilience:** Mitigates **Indirect Prompt Injection** through log sanitization, token budgeting, and XML delimiter fencing. Features a **Local Heuristic Circuit Breaker** that seamlessly takes over threat mitigation if the LLM provider experiences network outages or HTTP 429 rate limits.
* **Resilient Concurrency & I/O:** Multi-threaded pipeline backed by **SQLite in WAL mode**, connection-pooled HTTPS GeoIP lookups with exponential backoff (`tenacity`), and thread-safe TTL caching.
* **DevSecOps Quality Gate:** Containerized with drop-all Linux capabilities (`--cap-drop=ALL --cap-add=NET_ADMIN`). Automated CI/CD pipeline enforcing zero CVEs (`pip-audit`), strict Mypy typing, Ruff linting, and **>83% test coverage across 41 tests**.

---

### 3. 📓 [TryHackMe Writeups & Pentesting Notes](https://github.com/juaanmgg/cybersecurity-notes)
**Penetration Testing • Active Directory • Privilege Escalation • eJPTv2 Methodologies**  
*Structured, comprehensive documentation of practical machine compromises demonstrating professional penetration testing methodologies.*

* **Focus Areas:** Active Directory attack paths (AS-REP Roasting, DCSync, Pass-the-Hash), Windows Token Impersonation (`PrintSpoofer`, `GodPotato`), and Linux privilege escalation.
* **Methodology:** Detailed walkthroughs focusing not just on obtaining a root shell, but explaining the architectural flaw and source code misconfigurations that enabled the vulnerability.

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
| ☁️ **Cloud Security (CSPM)** | Production CLI Tool | Multi-cloud posture auditor for AWS/Azure with CI/CD breaking thresholds and PDF/JSON reporting. |
| 🛡️ **Autonomous SecOps (SOAR)** | Production Deployment | Engineered an enterprise AI SOC IPS pipeline with Hexagonal Architecture, prompt injection mitigation, and automated firewall rollbacks. |
| 🏢 **Active Directory Auditing** | Practical Compromise Labs | Deepening research into Kerberos delegation attacks, bloodhound analysis, and privilege escalation mechanics. |

---

## 🎓 Education & Certifications

- 🎓 **B.Sc. in Software Engineering** — University of Valladolid (UVa) *(Final Year)*
  - Core Focus: Software Architecture, Clean Code, Network Fundamentals, and Distributed Systems.
- 📚 **eJPTv2 / Ethical Hacking Preparation** — Rigorous, hands-on penetration testing methodologies.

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
- 📂 **GitHub:** [@juaanmgg](https://github.com/juaanmgg)

<div align="center">

**Open to relocation & remote opportunities • Ready to deliver technical impact from Day 1**

</div>
