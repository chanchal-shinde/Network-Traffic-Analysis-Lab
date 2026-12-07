# Network Traffic Analysis & Security Monitoring Lab

## About the Project

A hands-on networking and cybersecurity project focused on designing network topologies, generating network traffic, capturing packets, and analysing network communication.

This project uses Cisco Packet Tracer and Wireshark to explore network protocols, inspect packet behaviour, investigate connectivity issues, and develop practical network traffic analysis skills.

The project is divided into two phases:

- **Phase 1 — Manual Network Traffic Analysis:** Capturing, inspecting, and understanding network traffic using Wireshark and Cisco Packet Tracer.
- **Phase 2 — Python-Based Network Traffic Analysis:** Processing packet captures programmatically, analysing communication patterns, comparing network activities, and investigating unusual traffic behaviour using Python.

## Objectives

- Design and configure a functional network topology.
- Understand how devices communicate within a LAN.
- Capture and inspect network traffic using Wireshark.
- Analyse common network protocols and their behaviour.
- Investigate network connectivity issues through controlled experiments.
- Process and analyse packet captures using Python.
- Compare network traffic across different protocols and scenarios.
- Identify and investigate unusual network traffic patterns.

## Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Cisco Packet Tracer | Network topology design and simulation |
| Wireshark | Packet capture and manual traffic analysis |
| IPv4 Networking | Network addressing and communication |
| Python | Programmatic traffic analysis (Phase 2) |
| TShark | Packet information extraction (Phase 2) |
| Pandas | Data processing and analysis (Phase 2) |
| Matplotlib | Data visualisation (Phase 2) |
| Git & GitHub | Version control and documentation |

## Network Topology

The simulated network consists of:

- 1 Cisco 2811 Router
- 1 Cisco 2960-24TT Switch
- 3 PCs
- 1 Server

**Network Address:** `192.168.10.0/24`

The topology is used to generate network traffic and perform controlled networking experiments.

## Phase 1 — Manual Network Traffic Analysis

**Status: Completed**

Phase 1 focused on understanding network communication through practical experiments using Cisco Packet Tracer and Wireshark.

### Completed Experiments

| No. | Experiment | Status |
|---|---|---|
| 01 | ARP Analysis | Completed |
| 02 | ICMP Analysis | Completed |
| 03 | DNS Traffic Analysis | Completed |
| 04 | TCP Three-Way Handshake Analysis | Completed |
| 05 | TLS Traffic Analysis | Completed |
| 06 | Traceroute Analysis | Completed |
| 07 | Network Troubleshooting | Completed |

### Key Learning Outcomes

- Understanding ARP requests and replies.
- Analysing ICMP echo requests and replies.
- Inspecting DNS queries and responses.
- Understanding the TCP three-way handshake.
- Examining TLS handshake traffic.
- Investigating traceroute behaviour.
- Identifying physical connectivity and IP configuration problems.
- Using Wireshark filters to inspect network packets.

## Phase 2 — Python-Based Network Traffic Analysis

**Status: Planned**

Phase 2 will extend the experiments from Phase 1 by analysing actual packet captures using Python.

Instead of inspecting packets individually, this phase will focus on extracting structured packet information, analysing traffic statistics, comparing communication patterns, and investigating unusual network behaviour.

### Planned Analysis Modules

#### 1. Protocol Statistics

- Identify protocols present in packet captures.
- Count packets by protocol.
- Calculate protocol distribution.
- Compare protocol statistics across experiments.

#### 2. Packet Size and Traffic Volume Analysis

- Calculate total packet count and traffic volume.
- Analyse minimum, maximum, and average packet sizes.
- Examine packet-size distributions.
- Compare traffic volume across experiments.

#### 3. IP Communication Analysis

- Extract source and destination IP addresses.
- Identify frequently communicating devices.
- Analyse source-to-destination communication.
- Identify the most active network endpoints.

#### 4. Unusual Traffic Pattern Analysis

- Identify unusually high packet frequencies.
- Investigate repeated communication patterns.
- Examine unexpected destination activity.
- Identify traffic spikes using explainable detection rules.

### Experimental Comparison

Packet captures from Phase 1 will be used to compare different network activities, including:

- ARP communication
- ICMP communication
- DNS queries and responses
- TCP three-way handshake
- TLS traffic
- Traceroute
- Network troubleshooting scenarios

The analysis will focus on packet characteristics, protocol distribution, communication patterns, and differences between network scenarios.

### Planned Workflow

`PCAPNG Captures → TShark → CSV → Python/Pandas → Analysis → Visualisations → Experimental Report`

### Expected Deliverables

- Python-based packet analysis scripts.
- Structured packet data in CSV format.
- Protocol statistics and traffic measurements.
- IP communication analysis.
- Explainable unusual traffic pattern detection.
- Data visualisations and comparison tables.
- Experimental comparison report.
- Reproducible execution instructions.

## Current Repository Structure

```text
Network-Traffic-Analysis-Lab/
│
├── 01-ARP-Analysis/
├── 02-ICMP-Analysis/
├── 03-DNS-Analysis/
├── 04-TCP-Three-Way-Handshake/
├── 05-TLS-Analysis/
├── 06-Traceroute Analysis/
├── 07-Network Troubleshooting/
│
├── topology/
│
└── README.md
```

The current repository structure contains the seven completed Phase 1 experiments. Phase 2 directories and implementation files will be added as development progresses.

## Expected Learning Outcomes

By completing both phases, this project aims to demonstrate:

- Practical understanding of network communication and common protocols.
- Experience with network topology design and simulation.
- Ability to capture and inspect packets using Wireshark.
- Understanding of TCP/IP communication and troubleshooting.
- Python-based network traffic processing and analysis.
- Ability to compare network behaviour across different scenarios.
- Basic security monitoring and investigation techniques.
- Technical documentation and reproducible experimentation.

## Project Direction

**Phase 1:** Can I capture, inspect, and understand network traffic manually?

**Phase 2:** Can I use Python to analyse that traffic, compare network behaviour, and investigate unusual communication patterns?

Together, these phases form a practical Network Traffic Analysis and Security Monitoring Lab combining networking fundamentals, packet analysis, Python programming, and cybersecurity investigation.
