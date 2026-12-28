# Practical 02: Linux Log Analysis

## 1. Objective
To understand Linux logging mechanisms and investigate system activity, authentication records, and user login sessions.

## 2. Concepts Learned

- **System Logs:** Records of system activities and events.
- **Authentication Logs:** Records related to user authentication.
- **Systemd Journal:** Centralized logging system used by systemd.
- **Login History:** Records of previous user sessions.
- **Active Sessions:** Users currently logged into the system.

## 3. Lab Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Virtualization | Oracle VirtualBox |
| Terminal | Kali Terminal |
| User Account | kali |
| Practical Date | 24 December 2026 |

## 4. Commands Reference

| Command | Purpose |
|---|---|
| `cd /var/log` | Navigate to the log directory |
| `pwd` | Display current directory |
| `ls -lah` | List log files with detailed information |
| `sudo journalctl -n 20` | Display recent system journal entries |
| `ls -l /var/log/auth.log` | Check authentication log availability |
| `sudo tail -n 20 /var/log/auth.log` | Display recent authentication log entries |
| `ls -l /var/log/btmp` | Check failed-login database |
| `last -n 10` | Display recent login history |
| `who` | Display currently logged-in users |

## 5. Execution and Investigation

### Task 1: Explore Linux Log Directory

Navigated to `/var/log` and examined available log files.

Commands:
```bash
cd /var/log
pwd
ls -lah
```

### Task 2: Explore System Journal

Executed:
```bash
sudo journalctl -n 20
```

Purpose: Examine recent system events recorded by systemd.

### Task 3: Check Failed Login Database

Executed:
```bash
ls -l /var/log/btmp
```

Observed output:
```text
-rw-rw---- 1 root utmp 384 Dec 23 08:02 /var/log/btmp
```

Finding:
- The `btmp` file exists.
- Its size was 384 bytes.
- It is owned by root and associated with the utmp group.

### Task 4: Investigate Login History

Executed:
```bash
last -n 10
```

Observed:
- Multiple login sessions belonging to the `kali` account.
- Graphical sessions using `tty7`.
- Some sessions had recorded logout times.
- Some sessions were marked as still logged in.

The login history database began on 30 October 2026.

### Task 5: Investigate Active Sessions

Executed:
```bash
who
```

Observed output:
```text
kali seat0 2026-12-23 16:35 (:0)
```

Finding:
The `kali` account had an active graphical desktop session.

## 6. Troubleshooting

### Issue: lastb command not found

Attempted:
```bash
sudo lastb -n 10
```

The command was unavailable.

Further investigation:
```bash
which last
dpkg -S "$(which last)"
ls -l /usr/bin/last*
```

Observed:
```text
wtmpdb: /usr/bin/last
```

The `/usr/bin/last` command was a symbolic link to `wtmpdb`.

Conclusion:
The current Kali environment uses `wtmpdb` for login-history management. The traditional `lastb` command was unavailable.

## 7. Security Analysis

Linux login records are useful during security investigations.

A SOC analyst can examine:

- Historical login sessions.
- Currently active user sessions.
- Failed authentication records.
- Unexpected account activity.
- Unusual login patterns.

These records provide investigative evidence but do not independently establish unauthorized access.

## 8. Conclusion

This practical introduced Linux log analysis and authentication monitoring.

I explored the Linux logging directory, examined system journal entries, checked the failed-login database, and investigated historical and active user sessions.

I also identified a difference between traditional login-history utilities and the `wtmpdb` implementation used in my Kali environment.

