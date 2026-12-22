# 👋 Juan Merino Garrido | Software Engineer & Cybersecurity Researcher

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Juan%20Merino%20Garrido-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/juan-merino-garrido-14415a185)
[![Email](https://img.shields.io/badge/Email-mergarju05%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mergarju05@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-@juaanmgg-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/juaanmgg)

**4th Year Software Engineering Student** | **University of Valladolid (UVa)**  
Focusing on **Cybersecurity** • **Cloud Security & DevSecOps** • **Defensive Security Engineering**

</div>

---

## 🎯 About Me

I am a Software Engineering student focused on the intersection of **software engineering**, **cybersecurity**, and **cloud infrastructure**. Building security tools helps me understand how applications and systems work in practice—and how to make them more resilient.

My projects span cloud posture reviews, application security, defensive log analysis, and hands-on penetration-testing writeups. I value clear findings, root-cause analysis, safe defaults, and practical remediation.

### 🛡️ Core Competencies:
- **Cloud Security & DevSecOps:** AWS and Azure posture checks, CI-friendly reporting, security quality gates, and least-privilege read-only audits.
- **Offensive Security & Active Directory:** Linux/Windows enumeration and privilege escalation, Kerberos techniques, and practical vulnerability analysis documented in TryHackMe writeups.
- **Defensive Engineering & Blue Team:** Log analysis, heuristic and LLM-assisted threat classification, IP whitelisting, SQLite-backed tracking, and opt-in firewall responses with TTL rollback.
- **Application Security:** Local detection of exposed secrets, Supabase service-role keys, and missing Row Level Security coverage, with actionable remediation guidance.
- **Applied AI Agents:** Coursework with LangChain and LangGraph, including tool use, stateful workflows, and a deep-research pipeline.

---

## 🏆 Featured Projects

### 1. 🔐 [SupaSafe](https://github.com/juaanmgg/supasafe)
**AppSec • Local Security Scanner • Supabase • Node.js 22+ • SARIF**

*A local, deterministic scanner for AI-built applications that checks for exposed API keys and secrets, Supabase service-role keys, and database tables missing Row Level Security in migrations.*

* **Easy to run:** Scan a project with `npx supasafe`; the target app is never installed or run.
* **Actionable findings:** Includes explanations, remediation steps, fix prompts, and a read-only SQL query to check database RLS policies.
* **CI-ready and private:** Supports text, JSON, and SARIF output; scans locally without network requests and masks secrets in its output.

---

### 2. ☁️ [CloudTriage](https://github.com/juaanmgg/cloudtriage)
**DevSecOps • Cloud Security • AWS • Azure • Python 3.11+ • Docker**

*A read-only AWS and Azure security auditor that prioritizes high-impact cloud misconfigurations and creates actionable reports.*

* **AWS:** Checks MFA and access keys, internet-exposed SSH/RDP/database ports, S3 public-access controls, and CloudTrail management-event logging.
* **Azure:** Checks public storage access and network security groups exposing SSH or RDP.
* **DevSecOps ready:** Produces HTML, CSV, JSON, and PDF reports, with severity thresholds and exit codes for CI pipelines.

---

### 3. 🛡️ [HawkSift](https://github.com/juaanmgg/hawksift)
**Blue Team • Python 3.10+ • SQLite • Windows/Linux**

*A SOC log analyzer that groups suspicious activity by IP and classifies threats with a local heuristic engine or an optional LLM.*

* **Log and threat workflow:** Analyzes syslog, SSH, Apache, and Nginx logs; correlates slow brute-force attempts and distributed campaigns; supports IPv4/IPv6 whitelists.
* **Controlled response:** Starts in simulation mode. Firewall changes require the explicit `--auto-block` flag; supports `ufw` on Linux and `netsh` on Windows.
* **Persistence and rollback:** Stores threat state in SQLite and automatically removes firewall blocks when their TTL expires.

---

### 4. 📓 [TryHackMe Writeups & Cybersecurity Notes](https://github.com/juaanmgg/cybersecurity-notes)
**Penetration Testing • Active Directory • Privilege Escalation • eJPTv2 Methodologies**  
*A growing collection of TryHackMe machine writeups documenting practical methodology with an eJPTv2 focus.*

* **Focus areas:** Linux, Windows, and Active Directory enumeration, initial access, and privilege escalation.
* **Balanced perspective:** Writeups explain the underlying vulnerability and include a Blue Team section on detection and hardening.

---

### 5. 🤖 [AI Agents & Deep Research Course](https://github.com/juaanmgg/centroai-deepresearch-deep-research-from-scratch)
**Coursework • UVa / CentroAI • LangChain • LangGraph • Jupyter**

*Course notebooks covering agent fundamentals and a deep-research workflow, from scoping a question through research to report generation.*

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

### AI Agents & Research
![LangChain](https://img.shields.io/badge/LangChain-Agents-1C3C3C?style=for-the-badge)
![LangGraph](https://img.shields.io/badge/LangGraph-Stateful_Workflows-1C3C3C?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

</div>

---

## 🔬 Current Focus

| **Domain** | **Initiative** | **Technical Details** |
|:---|:---|:---|
| 🔐 **Application Security** | SupaSafe | Local rule-based scanner for exposed secrets, Supabase admin keys, and migration RLS gaps, with masked, actionable findings and SARIF output. |
| ☁️ **Cloud Security (CSPM)** | CloudTriage | Read-only AWS/Azure posture checks for identity, network exposure, S3, CloudTrail, and public storage, with CI thresholds and multi-format reports. |
| 🛡️ **Blue Team & SecOps** | HawkSift | Log-analysis pipeline with heuristic or optional LLM classification, SQLite tracking, and opt-in firewall responses with TTL rollback. |
| 🤖 **AI Agents** | Course notebooks | Exploring LangChain/LangGraph agents, tool use, stateful workflows, and deep-research report generation. |

---

## 🎓 Education & Certifications

- 🎓 **B.Sc. in Software Engineering** — University of Valladolid (UVa) *(Final Year)*
  - Core Focus: Software Architecture, Clean Code, Network Fundamentals, and Distributed Systems.

---

## 💬 Engineering & Security Philosophy

> *"The most lethal penetration tester is one who understands how software is engineered; the most effective defensive architect is one who knows exactly how systems are compromised."*

* 🛠️ **Build to Understand:** Developing security tools provides deeper insight into security flaws than merely running third-party scanners.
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
