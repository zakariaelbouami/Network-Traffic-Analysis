# UDP Traffic Analysis

## 1. Objective

Analyze UDP communication using Wireshark and understand how DNS requests and responses work over UDP.

## 2. Environment

- Operating System: macOS
- Tool: Wireshark
- Interface: en0
- Command used: nslookup google.com

## 3. UDP Request (Client to DNS Server)

| Field | Value |
|---|---|
| Source IP | 192.0.2.10 |
| Destination IP | 192.0.2.1 |
| Source Port | 60573 |
| Destination Port | 53 |

## 4. UDP Response (DNS Server to Client)

| Field | Value |
|---|---|
| Source IP | 192.0.2.1 |
| Destination IP | 192.0.2.10 |
| Source Port | 53 |
| Destination Port | 60573 |

## 5. Technical Analysis

The client sends a DNS request to the DNS server using UDP.

The client uses a temporary source port (60573), while the DNS server uses port 53.

The DNS server sends its response back to the client.

UDP does not require a three-way handshake before sending data.

## 6. Conclusion

Wireshark was used to capture and analyze UDP traffic.

The DNS request and response were successfully identified.

This exercise demonstrated how UDP communication works without establishing a connection.
