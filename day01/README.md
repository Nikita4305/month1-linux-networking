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

## System Observations & Security Relevance

> ### Disk and Memory
> - The main filesystem is mounted on `/`
> - `tmpfs` filesystems use RAM and are volatile
> - Disk usage is healthy; no immediate risk of log exhaustion
> - Swap is enabled, indicating memory pressure handling
>
> **Security relevance**
> - Disk exhaustion can prevent logging and hide attacker activity
> - Memory or swap abuse may indicate malware or runaway processes
> - Volatile filesystems cannot be relied on for persistence

---

> ### User and Privileges
> - Current user is non-root
> - User belongs to privileged groups such as `sudo`, `adm`, and `wireshark`
> - Group membership significantly expands system access
>
> **Security relevance**
> - Group membership is a common privilege escalation vector
> - Privileged users require stricter monitoring
> - Least-privilege enforcement reduces attack impact

---

> ### Filesystem Structure
> - Core system directories (`/`, `/etc`, `/var`, `/home`) are owned by `root`
> - Write permissions are restricted on sensitive paths
> - Symbolic links are used for `/bin`, `/lib`, and `/sbin`
>
> **Security relevance**
> - Writable system directories strongly indicate compromise
> - Permission misconfigurations can lead to full system takeover

---

> ### Logs and Processes
> - Logs are centralized under `/var/log`
> - Multiple services maintain independent logs
> - Many background processes run as `root`
>
> **Security relevance**
> - Logs are the primary source for incident investigation
> - Unknown root-owned processes require immediate analysis

