<a name="readme-top"></a>

<div align="center">

# Network Packet Sniffer in Python

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ali%20Abbas%20Qazi-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ali-abbas-qazi/)
[![GitHub](https://img.shields.io/badge/GitHub-Ali--Abbas--Qazi-181717?style=flat&logo=github&logoColor=white)](https://github.com/Ali-Abbas-Qazi)

*Capturing and analysing live network traffic with Python and Scapy, tested on Kali Linux and verified against Wireshark.*

</div>

| | |
|---|---|
| **Project** | Task 1 — Basic Network Sniffer |
| **Internship** | Arch Technologies — Cyber Security (Remote) |
| **Language** | Python 3.14 · Scapy 2.7 |
| **Platform** | Kali Linux (VirtualBox) |
| **Author** | Ali Abbas Qazi |
| **Category** | Network Security · Traffic Analysis · Python |

<div align="justify">

A command-line packet sniffer written in Python with Scapy. It captures live traffic from a network interface and prints, for every packet, the source and destination IP and port, the protocol, the TCP flags and a readable preview of the payload. It also decodes DNS queries, ARP requests and ICMP message types. When a capture ends it prints a protocol summary and can save the packets to a `.pcap` file that opens in Wireshark.

</div>

<p align="center">
  <img src="screenshots/04_live_capture.png" alt="Live packet capture" width="90%">
  <br><sub>Live capture showing HTTPS, DNS and UDP traffic with IPs, ports, flags and payloads.</sub>
</p>

---

## Table of Contents

- [Objective](#objective)
- [Features](#features)
- [How It Works](#how-it-works)
- [Installation and Usage](#installation-and-usage)
- [Results](#results)
- [What the Traffic Revealed](#what-the-traffic-revealed)
- [Repository Structure](#repository-structure)
- [Ethical Note](#ethical-note)

---

## Objective

Build a Python program that captures network traffic and makes it clear how data moves across a network and how a packet is put together. A sniffer is one of the first tools a security analyst reaches for, whether to troubleshoot a connection or to inspect traffic that looks wrong.

| Requirement | Covered by |
|---|---|
| Capture live network packets | Scapy's `sniff()` on the `eth0` interface |
| Analyse packet structure and content | Each packet decoded by layer (IP, TCP/UDP/ICMP, DNS, payload) |
| Learn how data flows and the basics of protocols | DNS lookups, the TCP handshake and ping traced packet by packet |
| Use a packet library | Built on Scapy 2.7 |
| Display source/destination IPs, protocols and payloads | Shown on every line, plus a summary at the end |

---

## Features

- Live capture on any interface, with an optional packet count
- Protocol labelling: ARP, DNS, HTTP, HTTPS, TCP, UDP, ICMP
- Source and destination shown as `ip:port`, with IPv4, IPv6 and ARP support
- TCP flags on every TCP line, so a handshake or a reset is easy to follow
- Readable payload preview, with unprintable bytes shown as dots
- Decoded DNS query names, ARP requests and ICMP message types
- BPF filters (`-f "icmp or udp port 53"`) to focus on specific traffic
- A closing summary: packet count per protocol and the busiest source addresses
- Saves to `.pcap` for analysis in Wireshark

---

## How It Works

Scapy does the capturing. Each packet it picks up is handed to `process_packet()`, which pulls out the fields worth showing, prints one line, and updates the counters behind the final summary. Packets are only kept in memory when a capture is being saved, so the tool can run for a long time without growing.

| Function | Job |
|---|---|
| `get_protocol()` | Labels the packet by inspecting its layers and ports |
| `get_addresses()` | Returns `ip:port` for source and destination |
| `extra_info()` | Decodes the DNS query, the ARP request and the ICMP type |
| `payload_preview()` | Shows the first 70 bytes of the payload as text |
| `process_packet()` | The callback that runs once per packet |
| `print_summary()` | Protocol counts and the top source addresses |

---

## Installation and Usage

On Kali, Scapy is usually already installed. If not, install it with apt so it works under `sudo`:

```bash
sudo apt update && sudo apt install python3-scapy -y
git clone https://github.com/Ali-Abbas-Qazi/Arch_Network_Sniffer.git
cd Arch_Network_Sniffer
```

Packet capture needs root, so every command runs with `sudo`.

| Option | Meaning | Example |
|---|---|---|
| `--list` | List network interfaces | `sudo python3 network_sniffer.py --list` |
| `-i` | Interface to sniff on | `-i eth0` |
| `-c` | Number of packets (0 = until Ctrl+C) | `-c 40` |
| `-f` | BPF filter | `-f "icmp or udp port 53"` |
| `-o` | Save packets to a pcap file | `-o capture.pcap` |

```bash
# capture 40 packets of any type
sudo python3 network_sniffer.py -i eth0 -c 40

# only DNS and ping traffic
sudo python3 network_sniffer.py -i eth0 -f "icmp or udp port 53" -c 12

# only plain HTTP
sudo python3 network_sniffer.py -i eth0 -f "tcp port 80" -c 10

# capture 100 packets and save them
sudo python3 network_sniffer.py -i eth0 -c 100 -o capture.pcap
```

---

## Results

The tool was tested with five captures covering normal browsing, filtered DNS and ICMP, a plaintext HTTP request, a failed connection, and a saved 100-packet capture.

The clearest test was the 100-packet capture, which was saved and opened in Wireshark to check the tool against an industry-standard analyser. The protocol counts matched exactly:

| Protocol | Tool count | Wireshark count | Match |
|---|---|---|---|
| DNS | 22 | 22 | Yes |
| HTTP | 12 | 12 | Yes |
| HTTPS | 66 | 66 | Yes |

<p align="center">
  <img src="screenshots/07_http_plaintext.png" alt="Plaintext HTTP request" width="90%">
  <br><sub>A plain HTTP request and response — the path, headers and server software are fully readable.</sub>
</p>

<p align="center">
  <img src="screenshots/09_wireshark.png" alt="Wireshark verification" width="90%">
  <br><sub>The saved 100-packet capture opened in Wireshark, matching the tool's counts exactly.</sub>
</p>

Full screenshots and analysis are in the report (`report/` folder).

---

## What the Traffic Revealed

- **HTTP is readable.** A plain HTTP request showed the path, the Host header, the user agent and the server software, all in clear text. Anyone on the same network could read it.
- **DNS gives away browsing.** DNS lookups travel unencrypted, so an observer sees every domain a user visits even when the sites themselves use HTTPS.
- **HTTPS still leaks the destination.** The site name travels in the clear in the TLS handshake (the SNI field), so encryption hides the content but not where you are going.
- **Scans stand out.** A failed connection showed up as repeated SYN packets with no reply, then a reset. The same pattern across many ports is how a port scan looks to an IDS.

---

## Repository Structure

```
Arch_Network_Sniffer/
├── network_sniffer.py     # the sniffer
├── README.md
├── report/
│   └── Ali_Abbas_Qazi_Cyber_Security_Month1.pdf
└── screenshots/           # capture and verification screenshots
```

---

## Ethical Note

All traffic in this project was generated by me, on my own virtual machine. Capturing other people's traffic without permission is illegal in most countries. Only run a sniffer on a network you own or are authorised to monitor.

<div align="right"><a href="#readme-top">↑ Back to top</a></div>
