# Wazuh SIEM Installation and Configuration

## 1. Project Overview

**Project:** Security Operations Center (SOC) Home Lab  
**SIEM Platform:** Wazuh  
**Manager Operating System:** Kali Linux  
**Endpoint Operating System:** Windows 11  
**Wazuh Version:** 4.14.9  

### Objective

The objective of this task was to install and configure Wazuh as a Security Information and Event Management (SIEM) platform.

Wazuh collects security-related logs from monitored endpoints, analyses security events, and displays alerts through its web dashboard.

The lab consists of:
- Kali Linux – Wazuh Server.
- Windows 11 – Monitored Endpoint.
- Wazuh Agent – Collects Windows security events.
- Wazuh Dashboard – Displays security alerts and monitoring information.

---

## 2. Understanding Wazuh Architecture

Wazuh operates through four major components:

| Component | Function |
|---|---|
| Wazuh Manager | Analyses incoming security events. |
| Wazuh Indexer | Stores and indexes security data. |
| Wazuh Dashboard | Provides a graphical interface for monitoring. |
| Wazuh Agent | Collects logs from monitored endpoints. |

### Architecture Flow

Windows Endpoint  
↓  
Wazuh Agent  
↓  
Wazuh Manager  
↓  
Wazuh Indexer  
↓  
Wazuh Dashboard

---

## 3. Installation Environment

The following environment was used:

| Parameter | Configuration |
|---|---|
| Server OS | Kali Linux |
| Endpoint OS | Windows 11 |
| SIEM | Wazuh |
| Installation Type | All-in-one deployment |
| Wazuh Version | 4.14.9 |
| Dashboard | Web-based |
| Browser | Firefox |

The following Wazuh packages were installed:

1. wazuh-manager
2. wazuh-indexer
3. wazuh-dashboard

---

## 4. Wazuh Installation Verification

After installation, we verified whether all three major services were running.

Command:

`sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard --no-pager`

Expected result:

All three services should display:

`Active: active (running)`

This confirms that the Wazuh components are running.

### Installed Package Versions

The installed package versions were:

- wazuh-manager: 4.14.9-1
- wazuh-indexer: 4.14.9-1
- wazuh-dashboard: 4.14.9-1

---

## 5. Accessing the Wazuh Dashboard

After installation, we accessed the dashboard through the web browser.

Dashboard address:

`https://localhost`

The dashboard provides access to:

- Security alerts.
- Agent monitoring.
- Security events.
- Threat detection.
- Endpoint monitoring.

We successfully logged into the Wazuh dashboard.

The installation archive was stored at:

`/home/kali/wazuh-install-files.tar`

---

## 6. Windows Endpoint Integration

After configuring the Wazuh server, we connected our Windows machine as a monitored endpoint.

### Windows Agent Configuration

The Wazuh Agent configuration file was located at:

`C:\Program Files (x86)\ossec-agent\ossec.conf`

We configured the Wazuh Manager address in this configuration file.

The initial server address was:

`192.168.54.6`

After updating the configuration, we restarted the Wazuh Agent service.

PowerShell command:

`Restart-Service WazuhSvc`

We verified the service using:

`Get-Service WazuhSvc`

Expected status:

`Running`

---

## 7. Network Connectivity Verification

We checked communication between Windows and the Kali Linux Wazuh server.

### Network Configuration

Initial network configuration:

| Device | IP Address |
|---|---|
| Kali Linux (Wazuh Server) | 192.168.54.6 |
| Windows Endpoint | 192.168.54.146 |

### Important Wazuh Ports

| Port | Protocol | Purpose |
|---|---|---|
| 1514 | TCP | Agent communication |
| 1515 | TCP | Agent registration |
| 55000 | TCP | Wazuh API |

### Connectivity Testing

We tested connectivity from Windows using PowerShell:

`Test-NetConnection 192.168.54.6 -Port 1514`

`Test-NetConnection 192.168.54.6 -Port 1515`

Both connectivity tests were successful.

This confirmed that Windows could communicate with the Wazuh server through the tested ports.

---

## 8. Agent Registration Verification

After configuring the Windows Agent, we opened the Wazuh Dashboard.

Navigation:

Agents → Windows-PC

Our Windows endpoint appeared with these details:

| Parameter | Value |
|---|---|
| Agent Name | Windows-PC |
| Agent ID | 001 |
| Operating System | Windows |
| Initial Status | Disconnected |
| Later Status | Active |

We successfully established communication between the Windows endpoint and Wazuh Manager.

---

## 9. Troubleshooting Performed

During the installation and configuration process, we encountered several issues.

### Issue 1: Agent Disconnected

Initially, the Windows agent appeared as disconnected.

**Investigation:**
- Checked the Windows Wazuh service.
- Verified the manager IP address.
- Tested network connectivity.
- Checked ports 1514 and 1515.

**Resolution:**

Corrected the manager address in the Windows agent configuration and restarted the Wazuh service.

### Issue 2: Dashboard API Connection Unavailable

After restarting Kali Linux, the dashboard displayed an API connection error.

**Investigation:**
- Checked Wazuh Manager status.
- Checked Wazuh Dashboard status.
- Investigated API connectivity.
- Verified that the API was listening on port 55000.

**Resolution:**

The dashboard API connection was subsequently restored.

### Issue 3: Network IP Address Changed

The Kali Linux machine was previously connected through a mobile hotspot and later connected to Wi-Fi.

This caused the network configuration and IP address to change.

**Learning:**

When the server's IP address changes, the Windows Agent configuration may need to be updated to point to the new Wazuh Manager address.

---

## 10. Learning Outcomes

Through this installation, I learned:

1. How to deploy a SIEM platform.
2. How Wazuh Manager, Indexer and Dashboard work.
3. How to configure a Windows endpoint.
4. How to integrate a Windows machine with a SIEM server.
5. How to verify network connectivity using PowerShell.
6. How to troubleshoot disconnected agents.
7. How to monitor endpoint security events.

---

## 11. Current Project Status

The basic Wazuh installation and Windows endpoint integration have been completed.

The next stage is to configure and verify Windows Security Event monitoring.

Our immediate objective is to detect:

**Windows Event ID 4625 – Failed Logon Attempt**

Once detected, we will verify whether Wazuh receives the event and generates the corresponding security alert.

This will demonstrate the practical functioning of our SOC monitoring environment.