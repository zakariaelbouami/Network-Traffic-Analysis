# 08 — Port Scan Detection with Wireshark

## 1. Objective
Learn to detect a TCP SYN port scan using Nmap and Wireshark.

## 2. Environment
- Operating System: macOS
- Tools: Wireshark and Nmap
- Network Interface: lo0
- Target IP: 127.0.0.1

## 3. Nmap Scan
Command:
sudo nmap -sS -p 22,80,443,5000,7000 127.0.0.1

| Port | State |
|---|---|
| 22 | Open |
| 80 | Closed |
| 443 | Closed |
| 5000 | Open |
| 7000 | Open |

## 4. Wireshark Filters

SYN requests:
tcp.flags.syn == 1 && tcp.flags.ack == 0

SYN-ACK responses:
tcp.flags.syn == 1 && tcp.flags.ack == 1

RST responses:
tcp.flags.reset == 1

## 5. Security Analysis
A TCP SYN scan sends connection requests to multiple ports on a target machine.

- SYN-ACK indicates an open port.
- RST indicates a closed port.
- No response may indicate filtering.

A large number of SYN requests from one source IP to multiple destination ports can indicate port scanning activity.

## 6. Conclusion
Nmap and Wireshark can be used together to identify open ports and analyze TCP connection attempts.

Port scanning can be legitimate or suspicious depending on the context.
