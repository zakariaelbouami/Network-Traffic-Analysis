# HTTP, HTTPS and TLS Traffic Analysis

## 1. Objective

Analyze HTTPS traffic using Wireshark and understand how TLS secures communication between a client and a server.

## 2. Environment

- Operating System: macOS
- Tool: Wireshark
- Interface: en0
- Website / Service: api.whatsapp.net

## 3. TLS Client Hello

| Field | Value |
|---|---|
| Source IP | 192.0.2.10 |
| Destination IP | 198.51.100.20 |
| Source Port | 49565 |
| Destination Port | 8009 |
| SNI | api.whatsapp.net |

## 4. TLS Server Hello

| Field | Value |
|---|---|
| Negotiated TLS Version | TLS 1.3 |
| Cipher Suite | TLS_AES_128_GCM_SHA256 |

## 5. Technical Analysis

The Client Hello message is sent by the client to begin the TLS handshake.

The Server Hello message responds to the client and selects the security parameters.

TLS 1.3 provides confidentiality, integrity and server authentication.

The cipher suite TLS_AES_128_GCM_SHA256 uses AES-128-GCM encryption.

## 6. HTTP vs HTTPS

HTTP does not encrypt application data.

HTTPS uses TLS to protect communication between the client and the server.

## 7. Conclusion

Wireshark was used to capture and analyze TLS traffic.

The Client Hello and Server Hello messages were identified.

The negotiated TLS version was TLS 1.3.
