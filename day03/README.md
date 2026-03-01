# Day 03 — Network Ports and Active Connections

## Commands Practiced

```bash
ss -tulnp
ss -tuln
sudo lsof -i
sudo nmap -sS localhost
```

---

# 1. Checking Listening Network Ports

Command:

```
ss -tulnp
```

Explanation of flags:

| Flag | Meaning |
|-----|------|
| t | TCP connections |
| u | UDP connections |
| l | Listening sockets |
| n | Show numeric IP/ports |
| p | Show process using the port |

Purpose:

Shows which programs are listening on network ports.

Example observations:

- `systemd-resolved` running on port **53 (DNS)**
- `systemd-resolved` using **5355 (LLMNR)**
- Browsers opening UDP sockets for communication

---

# 2. Viewing Ports Without Process Info

Command:

```
ss -tuln
```

Difference:

This command hides the **process information** and only shows open ports.

Useful when:

- Process visibility is restricted
- Quick overview of listening ports is needed

---

# 3. Identifying Processes Using Network Connections

Command:

```
sudo lsof -i
```

Meaning:

`lsof` = **List Open Files**

Since Linux treats network sockets as files, this command reveals which processes are using network connections.

Example processes observed:

| Process | Purpose |
|------|------|
| systemd-resolved | DNS resolution |
| NetworkManager | DHCP communication |
| Brave browser | HTTPS connections |
| Firefox | Active web traffic |
| Telegram | Encrypted messaging connections |
| OpenVPN | VPN tunnel |

Example connection:

```
Nikita:43558 -> github.com:https (ESTABLISHED)
```

Meaning:

The browser created an encrypted HTTPS connection to GitHub.

---

# 4. Scanning Open Ports with Nmap

Command:

```
sudo nmap -sS localhost
```

Explanation:

| Part | Meaning |
|----|----|
| nmap | Network scanner |
| -sS | SYN stealth scan |
| localhost | Target system |

A **SYN scan** sends only the first TCP packet to detect open ports without completing the connection.

This method is commonly used during:

- penetration testing
- reconnaissance
- vulnerability assessment

---

# Scan Result

```
All 1000 scanned ports are closed.
```

Meaning:

No services are exposed on the machine.

This indicates a **very small attack surface**, which is good for security.

---

# Security Relevance

These commands help security analysts:

- detect suspicious network services
- identify unexpected processes using the network
- monitor active connections
- detect backdoors or reverse shells
- identify open ports attackers could exploit

Port scanning is often the **first step in a cyber attack**.

Understanding these tools helps defenders detect malicious activity early.

---

# Key Concepts Learned

- Network ports
- Listening services
- Active TCP connections
- SYN scanning
- Process-network relationships
- Attack surface identification
