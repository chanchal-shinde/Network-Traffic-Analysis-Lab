# Experiment 04: TCP Three-Way Handshake Analysis

## 1. Objective

To understand how the Transmission Control Protocol (TCP) establishes a reliable connection between a client and a server using the three-way handshake mechanism.

The experiment examines the SYN, SYN-ACK, and ACK packets using Cisco Packet Tracer and Wireshark.

## 2. Tools and Technologies

- Cisco Packet Tracer
- Wireshark
- Windows PowerShell
- TCP/IP networking

## 3. Background

TCP is a connection-oriented transport-layer protocol. Before exchanging application data, a client and server establish a connection through a three-way handshake.

The handshake consists of three steps:

1. **SYN:** The client sends a connection request to the server.
2. **SYN-ACK:** The server acknowledges the request and responds with its own SYN.
3. **ACK:** The client acknowledges the server's response.

After these three steps, the TCP connection is established.

## 4. Part A: TCP Handshake Using Cisco Packet Tracer

### Network Configuration

The experiment used the existing simulated network topology.

| Device | IP Address |
|---|---|
| PC2 | 192.168.10.11 |
| Server0 | 192.168.10.20 |

- HTTP service on Server0: Enabled
- HTTP port: 80
- Client: PC2
- Server: Server0

### Procedure

1. Verified that the HTTP service was enabled on Server0.
2. Switched Packet Tracer to Simulation Mode.
3. Configured the event filters to display TCP traffic.
4. Opened the web browser on PC2.
5. Accessed `http://192.168.10.20`.
6. Inspected the TCP packets using PDU Information.

### Observations

**Packet 1: SYN**

- Direction: PC2 → Server0
- Source IP: 192.168.10.11
- Destination IP: 192.168.10.20
- Destination port: 80
- TCP Flags: `0x2`

The SYN flag indicates that PC2 is requesting a TCP connection.

**Packet 2: SYN-ACK**

- Direction: Server0 → PC2
- Source IP: 192.168.10.20
- Destination IP: 192.168.10.11
- Source port: 80
- TCP Flags: `0b00010010` (`0x12`)

The SYN and ACK flags indicate that Server0 acknowledges the client's request and agrees to establish the connection.

**Packet 3: ACK**

- Direction: PC2 → Server0
- TCP Flags: `0b00010000` (`0x10`)

The ACK flag confirms that PC2 acknowledges the server's response.

### Result

The TCP three-way handshake was successfully observed in Cisco Packet Tracer.

## 5. Part B: TCP Handshake Analysis Using Wireshark

### Procedure

1. Opened Wireshark and selected the active Wi-Fi interface.
2. Started packet capture.
3. Generated HTTPS traffic using Windows PowerShell:

   `curl.exe -v https://example.com`

4. Stopped the capture after the command completed.
5. Applied the display filter:

   `tcp.port == 443 && tcp.flags.syn == 1`

6. Identified matching SYN and SYN-ACK packets.
7. Inspected the TCP stream to identify the final ACK packet.

### Observations

The following three packets belonged to the same TCP connection.

**Packet 356: SYN**

- Source IP: `10.244.65.9`
- Destination IP: `172.64.148.235`
- Source port: `59329`
- Destination port: `443`
- TCP Stream Index: `33`
- TCP Flags: `0x002` (SYN)

The client initiated a TCP connection with the HTTPS server.

**Packet 372: SYN-ACK**

- Source IP: `172.64.148.235`
- Destination IP: `10.244.65.9`
- Source port: `443`
- Destination port: `59329`
- TCP Stream Index: `33`
- TCP Flags: `0x012` (SYN, ACK)

The server acknowledged the client's connection request and sent its SYN response.

**Packet 374: ACK**

- Source IP: `10.244.65.9`
- Destination IP: `172.64.148.235`
- Source port: `59329`
- Destination port: `443`
- TCP Stream Index: `33`
- TCP Flags: `0x010` (ACK)

The client acknowledged the server's response, completing the TCP three-way handshake.

### Wireshark Result

The three handshake packets were successfully identified in Wireshark. All three packets belonged to TCP stream 33.

## 6. Comparison: Packet Tracer and Wireshark

| Feature | Packet Tracer | Wireshark |
|---|---|---|
| Environment | Simulated network | Real network traffic |
| Application | HTTP | HTTPS |
| Destination port | 80 | 443 |
| Client | PC2 | Windows computer |
| Analysis | PDU Details | TCP packet details |
| Handshake | SYN, SYN-ACK, ACK | SYN, SYN-ACK, ACK |

Both tools demonstrated the same TCP connection-establishment mechanism.

## 7. Key Learnings

- Understood the purpose of TCP connection establishment.
- Identified SYN, SYN-ACK, and ACK flags.
- Learned to inspect TCP headers and packet details.
- Understood the role of source and destination ports.
- Used Wireshark display filters to isolate TCP traffic.
- Learned how to identify packets belonging to the same TCP stream.
- Observed TCP connection establishment in both simulated and real network environments.

## 8. Conclusion

The experiment successfully demonstrated the TCP three-way handshake using Cisco Packet Tracer and Wireshark.

The SYN, SYN-ACK, and ACK packets were identified and analyzed in both environments. This experiment provided practical understanding of TCP connection establishment and packet-level network analysis.

