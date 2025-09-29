# Task 5 – Capture and Analyze Network Traffic Using Wireshark

## Objective
Capture live network packets on my Windows machine and identify basic protocols and traffic types using Wireshark.

## Tool Used
Wireshark (Windows version)

## Method
- Installed and opened Wireshark as administrator.
- Selected my active Wi-Fi interface and started the capture.
- Visited a website and sent a ping to `8.8.8.8` to generate traffic.
- Captured packets for about 1 minute and then stopped.
- Used filters (`dns`, `arp`, `icmp`) to identify specific protocols.
---

## Results (Examples from My Capture)

| Protocol | Example Packet | Purpose / Observation |
|----------|----------------|-----------------------|
| **DNS** | `192.168.1.36 → 1.1.1.1` – Standard query A `activity.windows.com` → Response from 1.1.1.1 with CNAME and IP 20.44.229.112 | Shows name resolution of websites using Cloudflare DNS. |
| **ARP** | Frame 16: `42:ae:30:0e:3f:20` Broadcast “Who has 192.168.1.37? Tell 192.168.1.35” | Local network broadcast to find MAC address of IP 192.168.1.37. |
| **ICMP** | Frame 6364: `192.168.1.36 → 192.168.1.40` Echo (ping) request (reply in 6365) | Confirms network connectivity by sending and receiving ICMP echo packets. |

## Findings
During the capture I saw DNS queries and replies to Cloudflare DNS (1.1.1.1) and Google DNS (8.8.8.8), ARP broadcasts from my machine to locate local hosts, and ICMP Echo Requests/Replies between my machine (192.168.1.36) and 192.168.1.40 confirming connectivity. These packets show typical network traffic between my PC, local devices, and external servers.

## Conclusion
By capturing packets with Wireshark, I observed how my system communicates with local and external servers. DNS resolved hostnames, ARP mapped IP addresses to MAC addresses on my LAN, and ICMP verified connectivity. This exercise helped me understand real network traffic and protocols in action.

---
