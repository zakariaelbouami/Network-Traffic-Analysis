# DHCP Traffic Analysis

## 1. Objective
Analyze DHCP traffic and understand how a client obtains or renews an IP address.

## 2. Environment
- Operating System: macOS
- Tool: Wireshark
- Interface: en0

## 3. DHCP Request

| Field | Value |
|---|---|
| Client MAC Address | 02:00:00:00:00:10 |
| Requested IP Address | 192.0.2.10 |
| DHCP Message Type | Request |

## 4. DHCP ACK

| Field | Value |
|---|---|
| Client MAC Address | 02:00:00:00:00:10 |
| Client IP Address | 192.0.2.10 |
| DHCP Message Type | ACK |

## 5. Technical Analysis

DHCP automatically provides network configuration to clients.

DHCP uses UDP:
- Server port: 67
- Client port: 68

The DHCP Request message asks for an IP configuration.
The DHCP ACK message confirms the configuration.

## 6. DHCP DORA Process

- Discover: client searches for a DHCP server.
- Offer: server proposes an IP address.
- Request: client requests the proposed address.
- ACK: server confirms the configuration.

## 7. Conclusion

Wireshark was used to analyze DHCP traffic.
The Request and ACK messages were identified successfully.
