# Practical 03: SIEM Monitoring and Log Analysis Using Wazuh

## 1. Objective

The objective of this practical was to understand how a Security Information and Event Management (SIEM) platform collects, monitors, analyses, and detects security-related events.

We used Wazuh to monitor security events from our Windows endpoint and investigate system logs.

## 2. Introduction to SIEM

SIEM stands for Security Information and Event Management.

A SIEM platform collects security logs from different systems, analyses the collected information, identifies suspicious activities, and generates security alerts.

### Main Functions of SIEM

1. Log Collection – Collects logs from different devices.
2. Log Monitoring – Continuously monitors system activities.
3. Event Analysis – Analyses collected security events.
4. Threat Detection – Identifies suspicious activities.
5. Alert Generation – Generates alerts when suspicious activities are detected.
6. Incident Investigation – Helps security analysts investigate potential security incidents.

## 3. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Kali Linux | Wazuh server environment |
| Windows 11 | Monitored endpoint |
| Wazuh Manager | Security event analysis |
| Wazuh Agent | Endpoint log collection |
| Wazuh Indexer | Log storage and indexing |
| Wazuh Dashboard | Security monitoring interface |

## 4. SIEM Architecture

Our SOC lab follows this architecture:

Windows 11 Endpoint
↓
Wazuh Agent
↓
Wazuh Manager
↓
Wazuh Indexer
↓
Wazuh Dashboard
↓
Security Analyst

### Explanation

- Windows generates system and security events.
- Wazuh Agent collects configured logs.
- Wazuh Manager analyses incoming events.
- Wazuh Indexer stores the processed security information.
- Wazuh Dashboard provides a graphical interface to investigate events.

## 5. Linux Log Monitoring

Before working with Windows security events, we explored Linux system logs.

Linux stores important system and authentication information in the `/var/log` directory.

### Commands Used

**1. Navigate to the log directory**

`cd /var/log`

Purpose: Access the directory containing Linux system logs.

**2. Display the current directory**

`pwd`

Purpose: Verify the current working directory.

**3. List available log files**

`ls -lah`

Purpose: Display files, directories, permissions, and file sizes.

**4. Examine recent system logs**

`sudo journalctl -n 20`

Purpose: Display the latest 20 system journal entries.

**5. Check failed login records**

`ls -l /var/log/btmp`

Purpose: Verify the existence and permissions of the file that stores failed login records.

**6. Check login history**

`last -n 10`

Purpose: Display the last 10 login sessions.

**7. Check active user sessions**

`who`

Purpose: Identify currently logged-in users.

### Observation

During Linux log analysis:

- We explored the `/var/log` directory.
- We examined recent system journal entries.
- We located the `/var/log/btmp` file.
- We inspected login history using `last`.
- We checked active sessions using `who`.

The `lastb` command was unavailable in our Kali environment because of the installed `wtmpdb` implementation.

## 6. Windows Security Event Monitoring

Windows provides an Event Viewer utility that records system and security activities.

We use Windows Event Viewer to investigate security-related events.

### Steps to Access Windows Security Logs

1. Press `Win + R`.
2. Enter `eventvwr.msc`.
3. Open Windows Logs.
4. Select Security.
5. Click Filter Current Log.
6. Enter the required Event ID.
7. Click OK.

### Important Windows Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful account logon |
| 4625 | Failed account logon |
| 4634 | Account logoff |
| 4648 | Logon using explicit credentials |
| 4672 | Special privileges assigned to a new logon |

### Event ID 4625 – Failed Logon

Event ID 4625 represents an unsuccessful account logon attempt.

It is useful for investigating authentication failures.

Security analysts can examine this event to understand:
- Failed authentication attempts.
- The affected account.
- The logon type.
- The failure reason.
- The source information, when available.

**Current observation:** We filtered Windows Security logs for Event ID 4625, but initially found no matching entries.

Failure auditing is being configured and verified before generating a controlled test event.

## 7. Wazuh Security Event Monitoring

Wazuh provides a centralized interface for monitoring security events collected from configured endpoints.

After setting up the Wazuh environment, we examined the dashboard and its security monitoring capabilities.

### Important Monitoring Areas

1. Security Events
2. Security Alerts
3. Agent Status
4. System Monitoring
5. Authentication Events
6. Event Investigation

### Agent Information

Our Windows endpoint was configured with the following details:

| Parameter | Value |
|---|---|
| Agent Name | Windows-PC |
| Agent ID | 001 |
| Operating System | Windows |
| Agent IP (previous network) | 192.168.54.146 |

Note: The network configuration may change when switching between Wi-Fi and mobile hotspot connections.

## 8. Understanding Wazuh Alerts

Wazuh generates structured security alerts when incoming events match its detection rules.

An alert contains information such as:

| Field | Description |
|---|---|
| Timestamp | Date and time of the event |
| Agent | Device that generated the event |
| Rule ID | Identification of the detection rule |
| Rule Level | Alert severity level |
| Description | Explanation of the detected event |
| Location | Source of the collected log |
| Full Log | Original event information, when available |

### Understanding Alert Severity

Wazuh uses alert levels to communicate the importance of detected events.

Higher alert levels generally indicate events requiring greater attention.

A security analyst should investigate alerts based on their context rather than relying only on severity.

## 9. Practical Investigation Workflow

A SOC analyst generally follows this workflow:

1. Monitor incoming security events.
2. Identify unusual or suspicious activities.
3. Examine the generated alert.
4. Identify the affected endpoint.
5. Analyse the original event information.
6. Determine whether the activity is suspicious.
7. Document the investigation.
8. Recommend appropriate defensive actions.

## 10. Learning Outcomes

Through this practical, I learned:

1. The fundamentals of SIEM monitoring.
2. How Linux stores system and authentication logs.
3. How to investigate Linux login history.
4. How Windows Event Viewer records security events.
5. The importance of Windows Security Event IDs.
6. How Wazuh collects and analyses endpoint logs.
7. How structured security alerts support incident investigation.
8. The basic workflow followed by SOC analysts.

## 11. Current Project Status

### Completed Activities

- Explored Linux system logs.
- Examined Linux journal entries.
- Checked login history and active sessions.
- Installed the Wazuh SIEM platform.
- Configured the Windows endpoint.
- Tested network connectivity between Windows and Kali Linux.
- Accessed Wazuh Dashboard.
- Examined Wazuh alert data.

### Pending Activities

- Restore and verify Wazuh Dashboard API connectivity if required.
- Confirm Windows Agent connectivity on the current network.
- Enable Windows failed-logon auditing.
- Generate a controlled Event ID 4625.
- Verify that Wazuh receives the event.
- Investigate the corresponding Wazuh alert.
- Capture final screenshots and publish the documentation.

## 12. Conclusion

This practical introduced the fundamentals of SIEM monitoring and log analysis using Wazuh.

We explored Linux system logs, investigated Windows security events, and examined how Wazuh provides centralized security monitoring.

These activities establish the foundation for further SOC operations, including authentication monitoring, suspicious activity detection, alert investigation, and incident response.