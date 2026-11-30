

\# Wireshark Display Filter Cheat Sheet



\## Overview



A practical reference for Wireshark display filters used in network traffic analysis, SOC investigations, threat hunting, and network forensics.



This cheat sheet is organized into six progressive levels, from fundamental protocol filtering to advanced security investigation expressions.



Environment: Wireshark 4.6.x



\## Level 1 - Protocol Filtering



| Objective | Display Filter |

|---|---|

| IPv4 traffic | `ip` |

| IPv6 traffic | `ipv6` |

| TCP traffic | `tcp` |

| UDP traffic | `udp` |

| ICMP traffic | `icmp` |

| ARP traffic | `arp` |

| DNS traffic | `dns` |

| HTTP traffic | `http` |

| TLS traffic | `tls` |

| DHCP traffic | `dhcp` |

| SSH traffic | `ssh` |

| SMB2 traffic | `smb2` |

| ICMP Echo Requests | `icmp.type == 8` |

| ICMP Echo Replies | `icmp.type == 0` |

| ICMP Time Exceeded | `icmp.type == 11` |

| Exclude TCP | `!tcp` |

| TCP or UDP | `tcp || udp` |



\## Level 2 - IP Address and Port Filtering



| Objective | Display Filter |

|---|---|

| Traffic involving a host | `ip.addr == 192.168.1.10` |

| Source IP | `ip.src == 192.168.1.10` |

| Destination IP | `ip.dst == 192.168.1.10` |

| Exclude a host | `ip \&\& !(ip.addr == 192.168.1.10)` |

| TCP port 443 | `tcp.port == 443` |

| TCP source port | `tcp.srcport == 443` |

| TCP destination port | `tcp.dstport == 443` |

| UDP port 53 | `udp.port == 53` |

| UDP source port | `udp.srcport == 53` |

| UDP destination port | `udp.dstport == 53` |

| Multiple destination ports | `tcp.dstport in {22, 80, 443}` |

| Traffic involving a MAC address | `eth.addr == 00:11:22:33:44:55` |



\### Combined Examples



TCP traffic from a specific source:



```wireshark

tcp \&\& ip.src == 192.168.1.10

```



HTTPS traffic between two specific hosts:



```wireshark

ip.src == 192.168.1.10 \&\& ip.dst == 192.168.1.20 \&\& tcp.dstport == 443

```



UDP traffic to DNS or NTP ports:



```wireshark

ip.src == 192.168.1.10 \&\& udp.dstport in {53, 123}

```



\## Level 3 - Comparison Operators



| Operator | Meaning |

|---|---|

| `==` | Equal to |

| `!=` | Not equal to |

| `>` | Greater than |

| `<` | Less than |

| `>=` | Greater than or equal to |

| `<=` | Less than or equal to |

| `in` | Set or range membership |



\### Frame and Payload Filtering



| Objective | Display Filter |

|---|---|

| Frames larger than 1000 bytes | `frame.len > 1000` |

| Frames smaller than 100 bytes | `frame.len < 100` |

| Frames exactly 256 bytes | `frame.len == 256` |

| Frame number 256 | `frame.number == 256` |

| Frames numbered 50 through 150 | `frame.number in {50..150}` |

| TCP segments carrying payload | `tcp.len > 0` |

| TCP payload larger than 250 bytes | `tcp.len > 250` |

| UDP datagram length above 100 bytes | `udp.length > 100` |

| IPv4 TTL below 20 | `ip.ttl < 20` |

| IPv4 TTL above 120 | `ip.ttl > 120` |

| TCP destination port range | `tcp.dstport in {1000..2000}` |



\### Important Distinctions



\- `frame.number` identifies the frame sequence number.

\- `frame.len` represents the reported frame length.

\- `tcp.len` represents TCP payload length.

\- `udp.length` includes the UDP header and payload.

\- IP address fields must not be confused with transport port fields.



\## Level 4 - Logical Operators



| Operator | Meaning |

|---|---|

| `\&\&` | Logical AND |

| `||` | Logical OR |

| `!` | Logical NOT |



\### Practical Examples



Exclude ARP and ICMP:



```wireshark

!(arp || icmp)

```



SSH or RDP destination ports:



```wireshark

tcp.dstport in {22, 3389}

```



UDP traffic excluding DNS port 53:



```wireshark

udp \&\& !(udp.port == 53)

```



Unusual IPv4 TTL values:



```wireshark

ip.ttl < 20 || ip.ttl > 120

```



TCP payload excluding common web destination ports:



```wireshark

tcp.len > 0 \&\& !(tcp.dstport in {80, 443})

```



Traffic from a host to selected destination ports:



```wireshark

ip.src == 192.168.1.25 \&\& tcp.dstport in {21, 22}

```



Exclude multiple protocols:



```wireshark

!(dns || tcp || udp)

```



\### Operator Precedence



Use parentheses to explicitly group logical expressions and avoid unintended matches.



Incorrect:



```wireshark

ip.src == 192.168.1.100 \&\& udp.dstport == 53 || udp.dstport == 123

```



Correct:



```wireshark

ip.src == 192.168.1.100 \&\& (udp.dstport == 53 || udp.dstport == 123)

```



Simplified:



```wireshark

ip.src == 192.168.1.100 \&\& udp.dstport in {53, 123}

```



\## Level 5 - Advanced Expressions



\### String Matching



| Objective | Display Filter |

|---|---|

| DNS name containing google | `dns.qry.name contains "google"` |

| DNS name beginning with mail | `dns.qry.name matches "^mail"` |

| DNS name ending in .com | `dns.qry.name matches "\\\\.com$"` |

| DNS name longer than 75 bytes | `len(dns.qry.name) > 75` |

| HTTP GET requests | `http.request.method == "GET"` |

| HTTP POST requests | `http.request.method == "POST"` |

| HTTP status 404 | `http.response.code == 404` |

| TLS Client Hello | `tls.handshake.type == 1` |

| TLS Server Hello | `tls.handshake.type == 2` |

| TLS Server Name Indication | `tls.handshake.extensions\_server\_name` |



\### Regular Expression Symbols



| Symbol | Meaning |

|---|---|

| `^` | Beginning of string |

| `$` | End of string |

| `.` | Any character |

| `\*` | Zero or more repetitions |

| `+` | One or more repetitions |

| `\\\\.` | Literal dot in a quoted filter regex |

| `(a\\|b)` | Alternative expressions |



\### Subnet Filtering



| Objective | Display Filter |

|---|---|

| Traffic involving a subnet | `ip.addr == 192.168.1.0/24` |

| Source inside a subnet | `ip.src == 192.168.1.0/24` |

| Destination inside a subnet | `ip.dst == 192.168.1.0/24` |

| Source inside 10.0.0.0/8 | `ip.src == 10.0.0.0/8` |

| Destination outside a subnet | `ip \&\& !(ip.dst == 192.168.1.0/24)` |



\### TCP Flags



| Objective | Display Filter |

|---|---|

| SYN flag set | `tcp.flags.syn == 1` |

| ACK flag set | `tcp.flags.ack == 1` |

| FIN flag set | `tcp.flags.fin == 1` |

| RST flag set | `tcp.flags.reset == 1` |

| PSH flag set | `tcp.flags.push == 1` |

| Initial SYN packets | `tcp.flags.syn == 1 \&\& tcp.flags.ack == 0` |

| SYN-ACK packets | `tcp.flags.syn == 1 \&\& tcp.flags.ack == 1` |



\## Level 6 - SOC Investigation Filters



These filters identify traffic requiring further investigation. A matching packet does not independently establish malicious activity.



\### 6.1 Potential Network Reconnaissance



Initial TCP connection attempts:



```wireshark

tcp.flags.syn == 1 \&\& tcp.flags.ack == 0

```



Initial SYN packets from a specific host:



```wireshark

ip.src == 192.168.1.50 \&\& tcp.flags.syn == 1 \&\& tcp.flags.ack == 0

```



Investigate destination diversity, port diversity, timing, and connection outcomes before concluding that scanning occurred.



\### 6.2 SMB Connection Attempts



```wireshark

ip.src == 192.168.1.0/24 \&\& tcp.dstport == 445 \&\& tcp.flags.syn == 1 \&\& tcp.flags.ack == 0

```



Use for reviewing SMB connection attempts and potential lateral movement indicators.



SMB activity alone does not prove lateral movement.



\### 6.3 TCP Connection Resets



```wireshark

tcp.flags.reset == 1

```



Resets originating from a specific host:



```wireshark

ip.src == 10.0.0.50 \&\& tcp.flags.reset == 1

```



Resets may result from normal application behavior, closed ports, firewalls, or network problems.



\### 6.4 DNS Investigation



DNS queries:



```wireshark

dns.flags.response == 0

```



DNS responses:



```wireshark

dns.flags.response == 1

```



NXDOMAIN responses:



```wireshark

dns.flags.response == 1 \&\& dns.flags.rcode == 3

```



DNS TXT queries:



```wireshark

dns.flags.response == 0 \&\& dns.qry.type == 16

```



Long DNS query names:



```wireshark

dns.flags.response == 0 \&\& len(dns.qry.name) > 75

```



Queries ending in selected top-level domains:



```wireshark

dns.flags.response == 0 \&\& dns.qry.name matches "\\\\.(xyz|top)$"

```



Long names, TXT records, NXDOMAIN responses, and particular top-level domains are investigation leads, not proof of malicious activity.



\### 6.5 TCP Retransmissions



```wireshark

tcp.analysis.retransmission

```



Retransmissions involving a specific host:



```wireshark

ip.addr == 192.168.1.200 \&\& tcp.analysis.retransmission

```



Additional TCP analysis fields:



| Objective | Display Filter |

|---|---|

| Fast retransmissions | `tcp.analysis.fast\_retransmission` |

| Duplicate acknowledgments | `tcp.analysis.duplicate\_ack` |

| Out-of-order segments | `tcp.analysis.out\_of\_order` |

| Suspected missing segments | `tcp.analysis.lost\_segment` |

| Zero window | `tcp.analysis.zero\_window` |



These fields are Wireshark analysis indicators and may be influenced by packet loss, capture quality, and network conditions.



\### 6.6 Connections Outside Selected Service Ports



```wireshark

ip.src == 10.0.0.0/8 \&\& tcp.flags.syn == 1 \&\& tcp.flags.ack == 0 \&\& !(tcp.dstport in {22, 80, 443})

```



Useful for reviewing connection attempts outside a selected set of expected services.



\### 6.7 HTTP Investigation



HTTP requests:



```wireshark

http.request

```



HTTP POST requests:



```wireshark

http.request.method == "POST"

```



HTTP client errors:



```wireshark

http.response.code >= 400 \&\& http.response.code < 500

```



HTTP host field:



```wireshark

http.host

```



HTTP user-agent field:



```wireshark

http.user\_agent

```



Encrypted HTTPS application content is generally unavailable without authorized decryption material.



\### 6.8 Stream Analysis



Specific TCP stream:



```wireshark

tcp.stream == 0

```



Specific UDP stream:



```wireshark

udp.stream == 0

```



Replace the stream index with the value associated with the investigated conversation.



\## Common Syntax Mistakes



| Incorrect | Correct |

|---|---|

| `icmp.type = 8` | `icmp.type == 8` |

| `ipsrc == 192.168.1.10` | `ip.src == 192.168.1.10` |

| `tcp.srport == 443` | `tcp.srcport == 443` |

| `framel.len > 100` | `frame.len > 100` |

| `tcp.dstport in {22 80 443}` | `tcp.dstport in {22, 80, 443}` |

| `tcp.srcport == 192.168.1.10` | `ip.src == 192.168.1.10` |

| `tcp.flags.reset == 0` for resets | `tcp.flags.reset == 1` |



\## Display Filters vs Capture Filters



| Feature | Display Filters | Capture Filters |

|---|---|---|

| Purpose | Filter captured packets for analysis | Control which packets are captured |

| Syntax | Wireshark display filter language | Berkeley Packet Filter syntax |

| Application | During or after capture | Before capture |

| Hidden packets | Remain in the capture | Excluded packets are not collected |

| TCP port 443 example | `tcp.port == 443` | `tcp port 443` |

| Host example | `ip.addr == 192.168.1.10` | `host 192.168.1.10` |



\## Investigation Best Practices



\- Begin with broad traffic profiling.

\- Narrow filters progressively.

\- Validate filter syntax before interpretation.

\- Record matching packet counts.

\- Document supporting frame numbers.

\- Correlate observations across protocols.

\- Review conversations and stream context.

\- Distinguish anomalies from confirmed threats.

\- Consider alternative explanations.

\- Document analytical confidence and limitations.



\## References



\- \[Wireshark Official Documentation](https://www.wireshark.org/docs/)

\- \[Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/)

\- \[Wireshark User's Guide](https://www.wireshark.org/docs/wsug\_html\_chunked/)



\## Disclaimer



These filters are intended for authorized network analysis, cybersecurity education, and defensive security investigations.



Filter matches require contextual analysis before being classified as malicious.



