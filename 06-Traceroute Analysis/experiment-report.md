# Experiment 06: Traceroute Analysis

## 1. Aim

To identify and analyze the network route taken by packets from the local computer to Google Public DNS (`8.8.8.8`) using the Windows `tracert` command and Wireshark.

## 2. Tools Used

- **Windows PowerShell:** To execute the traceroute command.
- **Wireshark:** To capture and analyze ICMP packets.
- **Internet connection:** To communicate with the destination IP address.

## 3. Background Theory

Traceroute is a network diagnostic technique used to identify the intermediate routers (hops) between a source computer and a destination.

It works by sending multiple probes with gradually increasing Time To Live (TTL) values.

- Each router forwarding a packet decreases its TTL by at least one.
- When the TTL reaches zero, the router discards that particular packet.
- The router may send an ICMP Time Exceeded message (Type 11, Code 0) back to the source.
- By increasing the TTL, traceroute discovers successive responding routers.
- When a probe reaches the destination, the destination can send a reply.

### ICMP packet types observed

| ICMP Type | Meaning |
|---|---|
| Type 8 | Echo Request |
| Type 0 | Echo Reply |
| Type 11 | Time Exceeded |

## 4. Procedure

### Part A: Traceroute using Windows

1. Opened PowerShell.
2. Executed the following command:

   `tracert -d 8.8.8.8`

3. The command traced the route from the local computer to Google Public DNS.
4. Recorded the responding hop addresses and their response times.

### Part B: Packet Capture using Wireshark

1. Opened Wireshark and started capturing traffic on the active Wi-Fi interface.
2. Executed the traceroute command while the capture was running.
3. Stopped the capture after the trace completed.
4. Applied the display filter:

   `icmp`

5. Inspected Echo Requests, Time Exceeded messages, and Echo Replies.
6. Expanded an ICMP Time Exceeded packet to examine its outer IP header and embedded original packet information.

## 5. Observations

### A. Traceroute Results

**Source IP:** `10.244.65.9`  
**Destination IP:** `8.8.8.8`  
**Total responding hops:** 12

The following sequence of responding hop addresses was observed during the experiment:

| Hop | Responding IP address | Observed response times |
|---:|---|---|
| 1 | `10.244.65.200` | 1–4 ms |
| 2 | `192.168.72.131` | 20–54 ms |
| 3 | `192.168.116.3` | 37–49 ms |
| 4 | `192.168.116.33` | 32–82 ms |
| 5 | `192.168.251.35` | 25–59 ms |
| 6 | `182.76.50.2` | 38–75 ms |
| 7 | `182.76.50.1` | 46–59 ms |
| 8 | `182.79.141.205` | 32–38 ms |
| 9 | `72.14.212.48` | One response; two timeouts |
| 10 | `192.178.110.227` | Two responses; one timeout |
| 11 | `142.250.210.183` | 40–49 ms |
| 12 | `8.8.8.8` | 46–67 ms |

The destination `8.8.8.8` was successfully reached at hop 12, and the command displayed `Trace complete`.

### Understanding the Timeouts at Hops 9 and 10

Windows `tracert` normally sends three probes for each TTL value.

- At hop 9, one probe received a response, while two probes timed out.
- At hop 10, two probes received responses, while one probe timed out.

A timeout means that Windows did not receive a response within the specified waiting period.

It does **not** necessarily mean that the router discarded the packet due to TTL expiration or failed to forward it. A router may forward a probe but not respond to it, or its response may not reach the computer in time.

TTL expiration and timeout are different:

- **TTL expiration:** A router discards a particular probe when its TTL reaches zero and may send an ICMP Time Exceeded message.
- **Timeout:** The source computer does not receive a response within the waiting period.

Traceroute continues sending new probes with increasing TTL values. Therefore, a timeout for one probe does not stop the entire traceroute process.

Despite the partial timeouts at hops 9 and 10, subsequent probes received responses, and the destination was successfully reached at hop 12.

**Note:** The table represents the responding hop addresses observed during this test. It does not guarantee that every individual probe followed exactly the same path.

### B. Wireshark Packet Analysis

The `icmp` display filter showed the ICMP packets generated during the traceroute process.

The following packet types were observed:

- **Echo Request:** Sent from the local computer (`10.244.65.9`) towards the destination (`8.8.8.8`).
- **Time Exceeded:** Sent by intermediate routers when a probe's TTL expired.
- **Echo Reply:** Returned by the destination when it responded to a traceroute probe.

#### Analysis of an ICMP Time Exceeded Packet

**Packet number:** `1093`

The selected packet contained:

- Outer IPv4 source: `182.76.50.2`
- Outer IPv4 destination: `10.244.65.9`
- ICMP Type: `11` (Time Exceeded)
- ICMP Code: `0` (TTL exceeded in transit)

The packet also contained information about the original probe:

- Original source IP: `10.244.65.9`
- Original destination IP: `8.8.8.8`
- Original ICMP Type: `8` (Echo Request)
- Original sequence number: `18`

**Explanation:** The outer IP header identifies the router sending the error message and the computer receiving it. The embedded original packet information helps identify which probe caused the TTL expiration.

## 6. Key Findings

1. The traceroute experiment identified 12 responding hop addresses between the local computer and Google Public DNS.
2. Traceroute uses increasing TTL values to discover intermediate routers.
3. ICMP Time Exceeded messages help identify where a probe's TTL expired.
4. A timeout does not necessarily mean that a router failed to forward a packet.
5. Wireshark provided packet-level evidence of Echo Requests, Time Exceeded messages, and Echo Replies.
6. The destination `8.8.8.8` was successfully reached despite partial timeouts at intermediate hops.

## 7. Screenshots and Evidence

The following screenshots were captured:

1. `traceroute-command.png` — PowerShell output showing the route and completion.
2. `traceroute-packet-list.png` — Wireshark ICMP packet list.
3. `traceroute-time-exceeded.png` — Expanded ICMP Time Exceeded packet details.

## 8. Conclusion

The experiment successfully demonstrated how traceroute identifies responding intermediate routers between a source computer and a destination.

The route to Google Public DNS (`8.8.8.8`) was traced through 12 responding hops using the Windows `tracert` command.

Wireshark was used to inspect the ICMP packets involved in the process, including Echo Requests, Time Exceeded messages, and Echo Replies.

The experiment improved understanding of TTL, packet forwarding, intermediate routers, ICMP messages, and network route analysis. It also demonstrated that intermediate timeouts do not necessarily prevent successful communication with the final destination.
