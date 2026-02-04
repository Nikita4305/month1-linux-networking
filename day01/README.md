# Day 01 – Linux Fundamentals Refresh (Security Perspective)

## Reading
- The Linux Command Line – Chapter 1 (Shell overview)

## Objective
Refresh Linux fundamentals while observing the system from a security analyst’s point of view.

---

## Commands Executed

```bash
df
free
pwd
ls
whoami
id
uname -a
ls -l /
ls -ld /home /etc /var
ls /var/log
ps aux | head

---

## Observations

### Disk and Memory
- The main filesystem is mounted on `/`
- tmpfs filesystems use RAM and are volatile
- Disk usage is healthy; no immediate risk of log exhaustion
- Swap is enabled, indicating memory pressure handling

### User and Privileges
- Current user is non-root
- User belongs to privileged groups such as `sudo`, `adm`, and `wireshark`
- Group membership significantly expands system privileges

### Filesystem Structure
- Core system directories are owned by root
- Write permissions are restricted on sensitive paths
- Symbolic links are used for `/bin`, `/lib`, and `/sbin`

### Logs and Processes
- Logs are centralized under `/var/log`
- Multiple services maintain independent logs
- Many background processes run as root
## Security Relevance
### Disk and Memory Security

-Disk exhaustion can prevent logging and hide attacker activity

-Memory and swap usage can indicate malware or runaway processes

-tmpfs being volatile means attackers cannot rely on it for persistence

### Privilege and Access Control

-Group membership is a common privilege escalation vector

-Users in sudo or adm groups require stricter monitoring

-Least privilege principles are critical to reduce attack impact

### System Exposure
-Kernel version determines vulnerability exposure

-Publicly visible system details aid attacker reconnaissance

### Filesystem Integrity

-Writable files in /etc or /var are strong indicators of compromise

-Misconfigured permissions can lead to full system takeover

-Symbolic links can be abused if improperly secured

### Logging and Detection

-/var/log is the primary location for incident investigation

-Authentication, service, and application logs reveal attacker behavior

-Unknown or unexpected root-owned processes require immediate analysis
