# ARP Traffic Analysis

## 1. Objective

Analyze ARP communication using Wireshark and understand how IP addresses are mapped to MAC addresses.

## 2. Environment

- Operating System: macOS
- Tool: Wireshark
- Interface: en0
- Router IP: 192.0.2.1

## 3. ARP Request (Client to Router)

| Field | Value |
|---|---|
| Sender MAC | 02:00:00:00:00:10 |
| Sender IP | 192.0.2.10 |
| Target MAC | 00:00:00:00:00:00 |
| Target IP | 192.0.2.1 |

## 4. ARP Reply (Router to Client)

| Field | Value |
|---|---|
| Sender MAC | 02:00:00:00:00:01 |
| Sender IP | 192.0.2.1 |
| Target MAC | 02:00:00:00:00:10 |
| Target IP | 192.0.2.10 |

## 5. Technical Analysis

The ARP Request is sent by the client to discover the MAC address associated with the router's IP address.

The Target MAC address is initially unknown and is therefore set to 00:00:00:00:00:00.

The router responds with an ARP Reply containing its MAC address.

## 6. Conclusion

Wireshark was used to capture and analyze ARP traffic.

The ARP Request and ARP Reply were successfully identified.

This exercise demonstrated how ARP resolves IP addresses into MAC addresses on a local network.
