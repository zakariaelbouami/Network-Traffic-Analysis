# 09 - ICMP Traffic Analysis

## 1. Objective
Analyze ICMP traffic using Wireshark.

## 2. Environment
- Operating System: macOS
- Tool: Wireshark
- Network Interface: en0
- Target IP: 192.0.2.1
- Client IP: 192.0.2.10

## 3. Command Used
ping -c 20 192.0.2.1

## 4. Wireshark Filters
- icmp
- icmp.type == 8
- icmp.type == 0

## 5. Observations
- Echo Request (Type 8): sent by the Mac.
- Echo Reply (Type 0): sent by the router.
- 20 Echo Requests and 20 Echo Replies.
- Total: 40 ICMP packets.

## 6. Security Analysis
A normal Ping exchange is not an attack.
A very high number of ICMP requests in a short time may indicate suspicious activity, such as an ICMP flood.
Traffic volume alone is not enough to confirm an attack.

## 7. Conclusion
Wireshark helps identify ICMP communications and unusual traffic patterns.
