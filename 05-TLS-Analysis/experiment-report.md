# Experiment 05: TLS Traffic Analysis Using Wireshark

## 1. Aim
To capture and analyze TLS (Transport Layer Security) traffic using Wireshark and understand how TLS establishes a secure connection between a client and a server.

## 2. Tools Used
- Wireshark
- Windows PowerShell
- Internet connection
- HTTPS website: https://example.com

## 3. Theory
TLS (Transport Layer Security) is a security protocol used to protect communication between clients and servers.

It provides three important security properties:

- **Confidentiality:** Encrypts transmitted data.
- **Integrity:** Helps detect unauthorized modification of data.
- **Authentication:** Helps verify the identity of the server using digital certificates.

HTTPS uses TLS to secure web communication.

## 4. Procedure
1. Opened Wireshark and selected the active Wi-Fi interface.
2. Started packet capture.
3. Generated HTTPS traffic by accessing `https://example.com`.
4. Stopped the capture after the connection was established.
5. Applied the display filter `tls` to identify TLS packets.
6. Identified Client Hello and Server Hello messages.
7. Expanded the handshake protocol details to examine TLS parameters.
8. Observed the encrypted TLS application data.

## 5. Observations

**Client Hello:**
- Initiated by the client.
- Contains the TLS version information and supported cipher suites.
- May contain the Server Name Indication (SNI), depending on the connection.

**Server Hello:**
- Sent by the server in response.
- Indicates the selected TLS version and cipher suite.

**Encrypted Application Data:**
- Application data is protected by TLS encryption.
- Its actual contents cannot normally be read directly from the packet capture.

## 6. Screenshots / Evidence
1. `tls-packet-list.png` — TLS packet list showing Client Hello and Server Hello.
2. `tls-client-hello.png` — Expanded Client Hello packet details.
3. `tls-server-hello.png` — Expanded Server Hello packet details.

## 7. Result
Successfully captured and analyzed TLS traffic using Wireshark. Identified the Client Hello and Server Hello handshake messages and examined the TLS parameters exchanged during connection establishment.

## 8. Conclusion
This experiment demonstrated how TLS helps secure communication over HTTPS. Wireshark made it possible to inspect handshake metadata and observe encrypted application traffic without exposing the protected application content.
