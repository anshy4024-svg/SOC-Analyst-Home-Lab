# Practical 01: Linux System Reconnaissance

## 1. Objective

To understand the Linux command-line environment and identify basic system information using fundamental Linux commands.

The objectives are:
- Identify the currently logged-in user.
- Determine the system hostname.
- Understand the Linux filesystem structure.
- Retrieve basic kernel information.
- Identify available network interfaces.

## 2. Concepts

| Concept | Explanation |
|---|---|
| Linux Terminal | Interface used to execute commands in Linux. |
| Working Directory | The directory in which the user is currently operating. |
| Hostname | Name assigned to a computer. |
| Root Directory | The main directory of the Linux filesystem, represented by `/`. |
| Kernel | Core component responsible for managing system resources. |
| Network Interface | Component that enables network communication. |

## 3. Lab Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Virtualization | Oracle VirtualBox |
| Terminal | Kali Terminal |
| Project | SOC Analyst Home Lab |
| Practical Number | 01 |

## 4. Commands Reference

| Command | Purpose |
|---|---|
| `pwd` | Displays the current working directory. |
| `whoami` | Displays the current username. |
| `hostname` | Displays the system hostname. |
| `uname -a` | Displays kernel and system information. |
| `ls /` | Lists the root directory contents. |
| `ls -la /` | Displays detailed root directory information. |
| `ip addr` | Displays network interfaces and IP addresses. |

## 5. Execution Procedure

1. Started the Kali Linux virtual machine.
2. Opened the terminal.
3. Checked the current working directory.
4. Identified the logged-in user.
5. Retrieved the system hostname.
6. Examined kernel information.
7. Explored the root filesystem.
8. Inspected network interfaces.

## 6. Observations

The following observations were recorded during practical execution:

1. The `whoami` command identified the currently logged-in user as `kali`.
2. The `hostname` command displayed `kali` as the system hostname.
3. The `uname -a` command displayed the Linux kernel version and system architecture.
4. The `ls /` command displayed the main directories of the Linux filesystem.
5. The `ls -la /` command provided detailed information about filesystem directories, permissions and ownership.
6. The `ip addr` command displayed the available network interface and its network configuration.

All six commands were successfully executed.

## 7. Screenshots and Evidence

Store genuine execution screenshots in the `Screenshots` folder.

| Description |
|---|---|
| Current working directory |
| Current logged-in user |
| System hostname |
| Kernel information |
| Linux filesystem structure |
| Network interfaces |

## 8. Security Analysis

Linux system reconnaissance is an important foundation for Security Operations Center (SOC) operations.

The commands performed during this practical have the following security applications:

1. **User Identification:** Helps analysts identify which user account is currently operating the system.
2. **System Identification:** Hostname information helps distinguish systems during security investigations.
3. **Kernel Information:** Helps analysts understand the operating system environment and identify relevant security updates.
4. **Filesystem Exploration:** Knowledge of directories helps analysts locate configuration files, applications and security logs.
5. **Network Inspection:** Network interface information helps analysts understand system connectivity and investigate network-related events.

These activities provide foundational information that can support endpoint monitoring and security investigations.

## 9. Conclusion

Successfully completed the Linux System Reconnaissance practical using Kali Linux.

Practised fundamental Linux commands to identify the current user, retrieve system information, explore the filesystem and inspect network interfaces.

This practical established the foundation for further SOC Analyst activities, particularly Linux log analysis, endpoint monitoring and security event investigation.


## 10. Troubleshooting

During the preparation of the lab environment, access to the Kali Linux user account was initially unavailable because the login credentials had been forgotten.

The account password was successfully reset using the Kali Linux installer rescue environment.

A VirtualBox shared folder was subsequently configured to transfer practical screenshots from Kali Linux to the Windows host system.

Both troubleshooting tasks were completed successfully.


