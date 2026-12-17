# ICMP Traffic Analysis

## 1. Objective

Analyze ICMP traffic using Wireshark and understand how the Ping command works.

## 2. Environment

- Operating System: macOS
- Tool: Wireshark
- Interface: en0
- Command used: ping -c 4 192.0.2.1

## 3. ICMP Echo Request

| Field | Value |
|---|---|
| Source IP | 192.0.2.10 |
| Destination IP | 192.0.2.1 |
| Type | 8 (Echo Request) |
| Code | 0 |

## 4. ICMP Echo Reply

| Field | Value |
|---|---|
| Source IP | 192.0.2.1 |
| Destination IP | 192.0.2.10 |
| Type | 0 (Echo Reply) |
| Code | 0 |

## 5. Technical Analysis

The client sends an ICMP Echo Request to the router.

The router responds with an ICMP Echo Reply.

Type 8 represents an Echo Request, while Type 0 represents an Echo Reply.

Code 0 indicates a standard Echo message.

## 6. Conclusion

Wireshark was used to capture and analyze ICMP traffic.

The Echo Request and Echo Reply messages were successfully identified.

This exercise demonstrated how the Ping command uses ICMP to test network connectivity.
