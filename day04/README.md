# Day 04 — Packet Capture & ICMP Analysis (tcpdump)

## Objective

Understand how network packets travel and how to capture them in real time using `tcpdump`.

Today focused on observing ICMP (ping) traffic at packet level.

---

## Commands Used

```bash
sudo tcpdump -i wlan0 icmp
ping 8.8.8.8
```

---

## 1️⃣ What is tcpdump?

`tcpdump` is a packet capture tool that allows real-time monitoring of network traffic.

It captures raw packets flowing through a network interface.

- `-i wlan0` → capture packets on WiFi interface
- `icmp` → filter only ICMP protocol packets

---

## 2️⃣ Observing ICMP Traffic

While running:

```
ping 8.8.8.8
```

Captured packets showed:

```
IP Nikita > dns.google: ICMP echo request
IP dns.google > Nikita: ICMP echo reply
```

---

## 3️⃣ Understanding the Packet Structure

Example captured packet:

```
19:49:52.345990 IP Nikita > dns.google: ICMP echo request, id 2, seq 1, length 64
```

Breakdown:

| Field | Meaning |
|-------|---------|
| Timestamp | Time packet was captured |
| IP | IPv4 protocol |
| Source | Local machine |
| Destination | Target server |
| ICMP echo request | Ping request |
| seq | Sequence number |
| length | Payload size (64 bytes) |

The reply packet confirmed successful communication.

---

## 4️⃣ Network Flow Observed

For every ping:

1. Echo request sent
2. Echo reply received
3. Latency calculated using timestamp difference

This matches ping statistics seen earlier.

---

## 5️⃣ Security Relevance

Packet capturing is critical for:

- Incident response
- Threat hunting
- Detecting port scans
- Identifying reverse shells
- Monitoring suspicious outbound traffic

Even encrypted traffic reveals:

- Source IP
- Destination IP
- Port
- Protocol
- Timing patterns

Attackers cannot hide metadata.

Understanding packet flow helps in detecting:

- Reconnaissance activity
- Abnormal traffic patterns
- Data exfiltration attempts
- Command-and-control communication

---

## Key Concepts Learned

- Packet-level communication
- ICMP protocol
- Echo request and reply
- Network interfaces
- Real-time traffic monitoring
- Basic traffic analysis

Packet analysis forms the foundation of SOC-level monitoring and network defense.
