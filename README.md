# SOC Analyst Home Lab

A hands-on cybersecurity learning project focused on Linux fundamentals, log analysis, SIEM monitoring, Wazuh deployment, and security incident investigation.

This repository documents my practical learning journey towards becoming a SOC Analyst, using a home lab built with Kali Linux, Windows 11, and Wazuh.

---

## Project Overview

The objective of this project is to understand how Security Operations Center (SOC) environments work through practical exercises.

Instead of focusing only on theoretical concepts, this lab provides hands-on experience with system reconnaissance, log investigation, endpoint monitoring, security event analysis, and incident investigation.

## Lab Environment

| Component | Details |
|---|---|
| SIEM Platform | Wazuh |
| Server Operating System | Kali Linux |
| Endpoint Operating System | Windows 11 |
| Virtualization | Oracle VirtualBox |
| Terminal | Linux Terminal |
| Windows Administration | PowerShell |
| Log Monitoring | Wazuh Dashboard |
| Wazuh Version | 4.14.9 |

## Lab Architecture

The lab consists of a Kali Linux machine running the Wazuh server components and a Windows 11 machine running the Wazuh Agent.

```text
          WINDOWS 11 ENDPOINT
          -------------------
          Wazuh Agent
          Windows Event Logs
          Security Events
                  |
                  |
          Agent Communication
                  |
                  v
          KALI LINUX SERVER
          -----------------
          Wazuh Manager
          Wazuh Indexer
          Wazuh Dashboard
                  |
                  |
                  v
          SECURITY MONITORING
          -------------------
          Log Collection
          Event Analysis
          Alert Monitoring
          Incident Investigation
```

## Repository Structure

```text
SOC-Analyst-Home-Lab/
│
├── README.md
│
├── 01-Linux-Fundamentals/
│   ├── Notes.md
│   └── Screenshots/
│
├── 02-Linux-Log-Analysis/
│   ├── Notes.md
│   └── Screenshots/
│
├── 03-Wazuh-Installation/
│   ├── Notes.md
│   └── Screenshots/
│
├── 04-SIEM-Monitoring/
│   ├── Notes.md
│   └── Screenshots/
│
└── 05-Incident-Investigation/
    ├── Notes.md
    └── Screenshots/
```

## Practical Modules

### 01. Linux Fundamentals

**Objective:** Understand basic Linux commands and system reconnaissance.

Topics covered:
- Linux terminal fundamentals.
- User identification.
- Hostname identification.
- Kernel information.
- Linux filesystem structure.
- Network interface inspection.

[View Practical 01 Notes](01-Linux-Fundamentals/Notes.md)

**Screenshot:**

![Linux System Reconnaissance](01-Linux-Fundamentals/Screenshots/SS01-Linux-System-Reconnaissance.png)

---

### 02. Linux Log Analysis

**Objective:** Understand Linux logging mechanisms and investigate system activity.

Topics covered:
- Linux log directory exploration.
- System journal analysis using `journalctl`.
- Authentication log investigation.
- Failed login database exploration.
- Login history using `last`.
- Active user sessions using `who`.

[View Practical 02 Notes](02-Linux-Log-Analysis/Notes.md)

**Screenshot:**

![Linux Log Analysis](02-Linux-Log-Analysis/Screenshots/SS02-Linux-Log-Analysis.png)

---

### 03. Wazuh Installation and Configuration

**Objective:** Deploy a SIEM platform and connect a Windows endpoint.

Topics covered:
- Wazuh architecture.
- Wazuh Manager installation.
- Wazuh Indexer.
- Wazuh Dashboard.
- Windows Agent installation and registration.
- Agent connectivity verification.
- Network communication testing.

[View Practical 03 Notes](03-Wazuh-Installation/Notes.md)

**Screenshots:**

![Wazuh Installation](03-Wazuh-Installation/Screenshots/Wazuh%20-%20Installation%20I.png)

![Wazuh Dashboard](03-Wazuh-Installation/Screenshots/Wazuh%20-%20Installation%20III.png)

---

### 04. SIEM Monitoring

**Objective:** Understand centralized security monitoring and analyse security events using Wazuh.

Topics covered:
- SIEM fundamentals.
- Wazuh agent monitoring.
- Windows Security Event collection.
- Security alert analysis.
- Alert severity and rule levels.
- False Positive and Benign Positive classification.
- Basic event correlation.

[View Practical 04 Notes](04-SIEM-Monitoring/Notes.md)

**Screenshot:**

![SIEM Monitoring](04-SIEM-Monitoring/Screenshots/SIEM%20-%20MONITERING%20I.png)

---

### 05. Incident Investigation

**Objective:** Understand the incident investigation process and analyse security-related events.

Topics covered:
- Incident classification.
- True Positive and False Positive.
- True Negative and False Negative.
- Benign Positive.
- Incident severity and prioritisation.
- Windows Security Event ID analysis.
- Event ID 5379 investigation.
- Wazuh event archives.
- SHA-256 evidence integrity.
- Chain of Custody fundamentals.

[View Practical 05 Notes](05-Incident-Investigation/Notes.md)

**Screenshot:**

![Incident Investigation](05-Incident-Investigation/Screenshots/Incident%20-%20Investigation%20I.png)

---

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Kali Linux | Linux-based lab environment |
| Wazuh | SIEM and security monitoring |
| Windows 11 | Monitored endpoint |
| Oracle VirtualBox | Virtual machine environment |
| PowerShell | Windows administration and event investigation |
| Linux Terminal | System administration and log analysis |
| SHA-256 | Evidence integrity verification |
| Git & GitHub | Version control and project documentation |

## Skills Practised

Through this project, I have practised:

- Linux command-line operations.
- Linux system reconnaissance.
- Linux log analysis.
- Windows Security Event analysis.
- SIEM deployment and configuration.
- Wazuh agent integration.
- Security event monitoring.
- Alert investigation and classification.
- Basic incident response concepts.
- Digital evidence integrity verification.

## Key Learnings

This project helped me understand how security monitoring works in a practical environment.

I gained experience in collecting system information, examining logs, connecting endpoints to a SIEM platform, analysing security events, and understanding the responsibilities of a SOC Analyst.

I also learned that an alert does not automatically indicate a security incident. Proper investigation and contextual analysis are necessary before classifying an event.

## Future Improvements

This repository will continue to evolve as I develop my cybersecurity skills