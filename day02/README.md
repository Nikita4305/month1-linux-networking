# Day 02 — Networking Fundamentals for Cybersecurity

Today I explored the basics of networking in Linux and how systems communicate inside a network.  
Understanding networking is essential in cybersecurity because attackers and defenders both rely on network communication.

---

# 1. Inspect Network Interfaces

Command used:

```bash
ip a
```

Purpose:
Displays all network interfaces and their assigned IP addresses.

Example output observed:

```
wlan0: inet 192.168.1.15/24
```

Explanation:

- **wlan0** → Wireless network interface
- **192.168.1.15** → IP address assigned to my system
- **/24** → Subnet mask (255.255.255.0)

This means my device belongs to the network:

```
192.168.1.0 – 192.168.1.255
```

---

# MAC Address

Example:

```
link/ether 70:32:17:5e:cd:01
```

MAC Address is:

- A unique hardware address
- Assigned by the manufacturer
- Used for communication inside a local network

Unlike IP addresses, MAC addresses are usually **permanent**.

---

# Loopback Interface

Example:

```
lo
127.0.0.1
```

Loopback address represents the **local machine itself**.

It is used for:

- Testing network services locally
- Internal communication within the system

Example usage:

```bash
ping 127.0.0.1
```

---

# 2. View Routing Table

Command used:

```bash
ip route
```

Output observed:

```
default via 192.168.1.1 dev wlan0
192.168.1.0/24 dev wlan0
```

Explanation:

**Default gateway**

```
192.168.1.1
```

This is the router that sends traffic outside the local network.

If a device wants to communicate with the internet, packets go through the **default gateway**.

---

# 3. Address Resolution Protocol (ARP)

Commands used:

```bash
arp -a
```

and

```bash
ip neigh
```

Purpose:

Maps **IP addresses to MAC addresses**.

Example output:

```
192.168.1.3 at e6:8a:58:85:31:45
192.168.1.1 at f8:c4:f3:d5:aa:0b
```

This means:

| Device | IP Address | MAC Address |
|------|------|------|
Router | 192.168.1.1 | f8:c4:f3:d5:aa:0b |
Device | 192.168.1.3 | e6:8a:58:85:31:45 |

ARP allows devices inside a LAN to discover each other's MAC addresses.

---

# 4. Connectivity Testing

Command used:

```bash
ping 8.8.8.8
```

Purpose:

Tests network connectivity using **ICMP (Internet Control Message Protocol)**.

Example output:

```
64 bytes from 8.8.8.8
ttl=118
time=10ms
```

Explanation:

- **ICMP** → protocol used by ping
- **TTL (Time To Live)** → limits packet lifetime
- **time** → latency between systems

---

# Domain Name Testing

Command used:

```bash
ping -c 4 google.com
```

Observation:

The system resolved **google.com → 142.250.x.x**

This shows that **DNS (Domain Name System)** converts domain names into IP addresses.

---

# Error Observation

Command used:

```bash
ping 192.168.1.0
```

Output:

```
Destination Host Unreachable
```

Reason:

`192.168.1.0` represents the **network address**, not a host device.

Therefore it cannot respond to ping requests.

---

# Cybersecurity Relevance

Understanding networking helps security professionals:

- Detect suspicious network connections
- Identify unknown devices on a network
- Analyze communication between systems
- Investigate network-based attacks

Commands like `ip`, `arp`, and `ping` are fundamental tools used during **network reconnaissance and incident investigation**.

---

# Commands Practiced

```
ip a
ip route
arp -a
ip neigh
ping
ping -c 4 google.com
```

---

# Key Takeaways

- Every device in a network has an IP address.
- MAC addresses uniquely identify hardware.
- Routers act as gateways between networks.
- ARP maps IP addresses to MAC addresses.
- Ping uses ICMP to test connectivity.
- DNS converts domain names to IP addresses.

---

# Next Goal

Understand how services listen on network ports using:

```
ss -tulnp
```

This is essential for identifying running services and detecting suspicious network activity.
