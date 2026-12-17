# 09.2 - TCP Repeated Connections Analysis

## 1. Objective
Detect repeated TCP connection attempts using Wireshark.

## 2. Environment
- Operating System: macOS
- Tool: Wireshark
- Interface: lo0
- Source IP: 127.0.0.1
- Destination IP: 127.0.0.1
- Destination Port: 9999

## 3. Command Used
for i in {1..10}; do nc -z -w 1 127.0.0.1 9999; done

## 4. Wireshark Filters
- tcp.port == 9999
- tcp.flags.syn == 1 && tcp.flags.ack == 0
- tcp.flags.reset == 1

## 5. Observations
- Repeated TCP connection attempts were generated.
- SYN packets represent connection requests.
- RST packets indicate that the destination port is closed.
- The source and destination IP addresses are 127.0.0.1.

## 6. Security Analysis
Repeated connection attempts to a closed port may indicate network reconnaissance.
However, repeated attempts alone do not prove malicious activity.

## 7. Conclusion
Wireshark helps identify repeated TCP connection attempts and potentially suspicious network behavior.
