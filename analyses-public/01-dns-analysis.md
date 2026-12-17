# DNS Traffic Analysis

## 1. Objective
Analyze a DNS request using Wireshark.

## 2. Environment
- Operating System: macOS
- Tool: Wireshark
- Command used: nslookup example.com

## 3. Observations

| Field | Observed value |
|---|---|
| Source IP | 192.0.2.10 |
| Destination IP | 192.0.2.1 |
| Destination port | 53 |
| Requested domain | example.com |
| Protocol | DNS |

## 4. Technical Analysis

The computer sends a DNS request for example.com
to the local DNS server.

The destination port is 53, the standard DNS port.

DNS is used to resolve domain names into IP addresses.

## 5. Conclusion

The capture demonstrates how a DNS request is
sent from a client to a DNS server.

## 6. Tool
Wireshark

## 7. DNS Response Analysis

The DNS server returned a response for example.com.

| Field | Observed value |
|---|---|
| Domain | example.com |
| Record type | A |
| Returned IPv4 address | 203.0.113.10 |

## 8. Query and Response

- Query: The client requests the IP address of a domain.
- Response: The DNS server returns the requested information.

## 9. Conclusion

The analysis demonstrates a complete DNS resolution:
a client sends a DNS query and receives an IPv4 address.
