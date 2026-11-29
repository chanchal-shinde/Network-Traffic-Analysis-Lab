# Experiment 02: ICMP Traffic Analysis Using Cisco Packet Tracer and Wireshark

## 1. Objective

The objective of this experiment is to understand and analyze the Internet Control Message Protocol (ICMP) by:

- Simulating ICMP Echo Request and Echo Reply communication in Cisco Packet Tracer.
- Observing how ICMP packets travel between devices in a simulated network.
- Capturing real ICMP traffic using Wireshark.
- Examining ICMP packet fields, including Type, Code, Identifier, Sequence Number, and Checksum.
- Comparing simulated ICMP communication with real network traffic.

## 2. Tools Used

Cisco Packet Tracer :- Network simulation and ICMP packet-flow analysis 
Wireshark :- Capturing and inspecting real ICMP traffic 
Windows Command Prompt :- Generating ping requests 

## 3. Part A: ICMP Analysis Using Cisco Packet Tracer

### 3.1 Network Configuration

The previously created network topology was used for this experiment.

The topology consists of:

- One Cisco 2811 router
- One Cisco 2960 switch
- Three PCs
- One server

The ICMP communication was initiated from PC2 to Server0.

**Relevant IP configuration:**

Router gateway :- 192.168.10.1 
PC2 :- 192.168.10.11 
Server0 :- 192.168.10.20 

### 3.2 Experiment Procedure

1. Opened the existing network topology in Cisco Packet Tracer.
2. Switched to Simulation Mode.
3. Configured the event filter to display ICMP packets.
4. Opened the Command Prompt on PC2.
5. Executed the command:
ping 192.168.10.20
6. Observed the ICMP packets travelling between PC2, the switch, and Server0.
7. Inspected the PDU details of the Echo Request and Echo Reply packets.

### 3.3 ICMP Echo Request Observations

PC2 generated an ICMP Echo Request directed towards Server0.

**Observed packet details:**

Source IP :- 192.168.10.11 
Destination IP :- 192.168.10.20 
Source MAC :- 0040.0B6D.2E7D 
Destination MAC :- 0060.70B4.A157 
IP Protocol :- 0x01 
ICMP Type :- 0x08 
ICMP Code :- 0x00 
Identifier :- 0x0002 
Sequence Number :- 1 

ICMP Type 8 represents an Echo Request. The request is sent to check whether the destination device is reachable.

### 3.4 ICMP Echo Reply Observations

After receiving the Echo Request, Server0 generated an ICMP Echo Reply directed back towards PC2.

**Observed packet details:**

Source IP :- 192.168.10.20 
Destination IP :- 192.168.10.11 
Source MAC :- 0060.70B4.A157 
Destination MAC :- 0040.0B6D.2E7D 
IP Protocol :- 0x01 
ICMP Type :- 0x00 
ICMP Code :- 0x00 
Identifier :- 0x0002 
Sequence Number :- 1 

ICMP Type 0 represents an Echo Reply. The matching identifier and sequence number associate the reply with the original request.

### 3.5 PDU and Packet Flow Analysis

The simulation demonstrated the following communication sequence:

1. PC2 generated an ICMP Echo Request.
2. The switch received the packet from PC2.
3. The switch forwarded the packet towards Server0.
4. Server0 received the request and generated an Echo Reply.
5. The switch forwarded the reply towards PC2.
6. PC2 received the Echo Reply.

The Ethernet source and destination MAC addresses were reversed in the reply, while the IP source and destination addresses were also reversed.

## 4. Part B: Real ICMP Traffic Analysis Using Wireshark

### 4.1 Experiment Setup

Unlike Packet Tracer, which simulates network communication internally, Wireshark was used to capture actual network traffic from the computer's active Wi-Fi interface.

The Windows Command Prompt was used to generate ping traffic towards the local default gateway.

The ping command used was:

ping 192.168.1.1

The command output showed:

- Packets sent: 4
- Packets received: 4
- Packets lost: 0
- Packet loss: 0%

The reported round-trip times were:

- Minimum: 4 ms
- Maximum: 18 ms
- Average: 10 ms

### 4.2 Wireshark Capture

The saved Wireshark capture was opened and filtered using:

icmp

The capture showed ICMP Echo Requests travelling from the computer to the local router and corresponding Echo Replies travelling back.

**Observed addresses:**

 Local computer - 192.168.1.119 |
| Local router | 192.168.1.1 |

### 4.3 Wireshark Echo Request Analysis

Packet Number: 1167

The selected packet represented an ICMP Echo Request sent from the local computer to the router.

**Observed packet details:**

Source IP :- 192.168.1.119 
Destination IP :- 192.168.1.1
Source MAC :- 0c:9a:3c:04:40:e3 
Destination MAC  5c:62:8b:fa:74:b8 
ICMP Type :- 8 — Echo Request 
ICMP Code :- 0 
Checksum :- 0x4d3e — Correct 
Identifier :- 1 
Sequence Number :- 29 
Data Length :- 32 bytes 

The packet details confirmed that the computer generated a valid ICMP Echo Request.


### 4.4 Wireshark Echo Reply Analysis

Packet Number: 1168

The selected packet represented the router's ICMP Echo Reply to the computer.

**Observed packet details:**

Source IP :- 192.168.1.1 
Destination IP :- 192.168.1.119 
ICMP Type :- 0 — Echo Reply 
ICMP Code :- 0 
Checksum :- 0x553e — Correct 
Identifier :- 1 
Sequence Number :- 29 
Data Length :- 32 bytes 
Response Time :- 5.855 ms 

The matching identifier and sequence number confirmed that this reply corresponded to the previously inspected Echo Request.

### 4.5 Additional ICMP Observations

The Wireshark capture also contained four earlier ICMP messages displaying:
Destination unreachable (Fragmentation needed)

These packets were sent from the local router towards the computer.

They are separate ICMP events from the successful Echo Request and Echo Reply exchanges examined above. Their cause was not investigated further in this experiment.

### 4.6 Overall Wireshark Packet Capture

The packet list displayed multiple Echo Request and Echo Reply pairs.

The observed packets included sequence numbers 29, 30, 31, and 32. Each request had a corresponding reply.

The requests showed a TTL of 128, while the replies showed a TTL of 64 in the packet list.


**Important distinction:** Wireshark captured traffic generated by the local computer, not the simulated packets inside Cisco Packet Tracer.

## 5. Results

The experiment successfully demonstrated:

1. Generation of ICMP Echo Requests from a source device.
2. Reception and processing of ICMP Echo Requests by the destination device.
3. Generation of corresponding ICMP Echo Replies.
4. Analysis of ICMP Type and Code fields.
5. Identification of source and destination IP and MAC addresses.
6. Inspection of ICMP identifiers, sequence numbers, checksums, and payload length.
7. Successful real-world ping communication with the local router, with zero packet loss in the reported test.

## 6. Conclusion

This experiment provided practical experience in understanding and analyzing ICMP communication using Cisco Packet Tracer and Wireshark.

Cisco Packet Tracer helped demonstrate how ICMP Echo Requests and Echo Replies travel through a simulated network topology. Wireshark provided an opportunity to capture and inspect actual ICMP packets exchanged between the computer and its local router.

By examining packet headers and comparing request and reply messages, the experiment improved understanding of ICMP communication, packet structure, network reachability testing, and basic packet analysis.

The experiment also demonstrated the difference between simulated network traffic and real network traffic captured through a physical network interface.
