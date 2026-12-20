# Task 5: Capture and Analyze Network Traffic Using Wireshark

Cyber Security Internship (Elevate Labs)

## Objective
Capture live network packets with Wireshark, filter them by protocol, and identify basic protocols and traffic types.

## Environment
- OS: Kali Linux (kali-rolling), 64-bit
- Tool: Wireshark 4.6.10
- Interface: eth0 (10.0.2.15)
- Capture: 168 packets in about 2.5 minutes (146.8 seconds), 20 Dec 2026

## What I did
1. Verified Wireshark on Kali Linux and found the active interface with `ip a`.
2. Started a capture on `eth0` with `sudo wireshark`.
3. Generated traffic with `ping`, `nslookup` and `curl` (HTTP and HTTPS).
4. Stopped the capture and applied display filters: `dns`, `tcp`, `icmp`, `http`, `tls`.
5. Reviewed Statistics > Protocol Hierarchy.
6. Exported the capture as `capture.pcap` and verified it with `capinfos`.

## Protocols identified
| Protocol | Packets | Share |
|---|---|---|
| TCP | 88 | 52.4% |
| ICMP | 40 | 23.8% |
| UDP / DNS | 36 | 21.4% |
| TLS | 25 | 14.9% |
| HTTP | 4 | 2.4% |
| ARP | 4 | 2.4% |

## Files in this repository
- `capture.pcap`: the packet capture (open it with Wireshark)
- `Wireshark_Report.pdf`: full report with screenshots, packet details and interview answers
- `Wireshark_Report.docx`: editable version of the report
- `README.md`: this file

## Key concepts
Packet capture, protocol analysis, TCP/IP, display filters, network troubleshooting.
