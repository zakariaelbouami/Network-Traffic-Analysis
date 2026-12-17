# TCP Traffic Analysis

## 1. Objective

Analyze TCP connection establishment using Wireshark and identify the TCP Three-Way Handshake.

## 2. Environment

- Operating System: macOS
- Tool: Wireshark
- Interface: en0
- Website visited: https://example.com

## 3. SYN Packet (Client to Server)

| Field | Value |
|---|---|
| Source IP | 192.0.2.10 |
| Destination IP | 198.51.100.10 |
| Source Port | 64390 |
| Destination Port | 443 |
| TCP Flag | SYN |

## 4. SYN-ACK Packet (Server to Client)

| Field | Value |
|---|---|
| Source IP | 198.51.100.10 |
| Destination IP | 192.0.2.10 |
| Source Port | 443 |
| Destination Port | 64390 |
| TCP Flags | SYN, ACK |

## 5. ACK Packet (Client to Server)

| Field | Value |
|---|---|
| Source IP | 192.0.2.10 |
| Destination IP | 198.51.100.10 |
| Source Port | 64390 |
| Destination Port | 443 |
| TCP Flag | ACK |

## 6. Technical Analysis

The TCP Three-Way Handshake consists of three steps:

1. SYN: The client initiates a connection with the server.
2. SYN-ACK: The server acknowledges the request and responds.
3. ACK: The client confirms the connection.

The client uses port 64390 as its temporary source port, while the server uses port 443, the standard HTTPS port.

## 7. Conclusion

Wireshark was used to capture and analyze TCP traffic.

The three packets of the TCP Three-Way Handshake were successfully identified.

This analysis confirms that the TCP connection was established successfully.
