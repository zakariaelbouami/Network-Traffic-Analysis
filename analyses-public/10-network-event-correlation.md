# 10 - Network Event Correlation

## 1. Objective
Correlate TCP events to identify normal and potentially suspicious network behavior.

## 2. Environment
- Operating System: macOS
- Tool: Wireshark
- Interface: lo0
- Client IP: 127.0.0.1

## 3. Commands Used
- for i in {1..10}; do nc -z -w 1 127.0.0.1 9999; done
- ssh 127.0.0.1

## 4. Wireshark Filters
- tcp
- tcp.port == 9999
- tcp.port == 22
- tcp.flags.syn == 1
- tcp.flags.syn == 1 && tcp.flags.ack == 1

## 5. Observations

### Port 9999
- Repeated connection attempts.
- SYN followed by RST.
- Port closed.

### Port 22
- SYN sent by the client.
- SYN-ACK received from the SSH service.
- ACK sent by the client.
- TCP connection established.

## 6. Security Analysis
Repeated connection attempts may indicate network reconnaissance. SSH is important to monitor because it provides remote access.

These were controlled local tests, not evidence of an actual attack.

## 7. Conclusion
Correlating network events helps identify unusual behavior and understand network security.
