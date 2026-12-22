# DFIR Investigation

Investigation of three packet captures from a simulated managed service provider, completed for the Ethical Hacking and Intrusion Detection module at Sheffield Hallam University.

**Full report:** [NID_Assessment_Report_Final.docx](NID_Assessment_Report_Final.docx)

## What I found

| Sensor | Finding |
|---|---|
| Main | An internal Windows host infected with DarkGate malware, sending 250 command-and-control beacons |
| Main | A TCP SYN port scan of over 3,000 connections against three internal targets |
| Main | Inbound scanning and exploit attempts, including Mirai and Zmap activity |
| Cust-A | The same infected host sending 800 more beacons, showing the infection was still active |
| Cust-B | 25 Log4Shell (CVE-2021-44228) exploitation attempts from at least eight IP addresses, some disguised to get past simple string matching |

## What I produced

- Six Suricata detection rules covering DarkGate infrastructure, SYN scans, literal and obfuscated Log4Shell, and outbound callbacks
- Immediate, medium-term and strategic security recommendations

## Tools

Security Onion 2.4.200 (Suricata, Zeek and Hunt), Wireshark, and PowerShell for decoding Base64 payloads.

## How I worked

1. Reviewed the top source and destination IPs and ports
2. Sorted Suricata alerts by rule and severity
3. Looked closely at the high-severity events
4. Compared findings across the three sensors

Security Onion's alerts did not flag the Log4Shell traffic, so I found it by filtering the packets in Wireshark.

## Limits

I had no endpoint data for the infected host and no Java logs for the web server, so I could not confirm whether any Log4Shell attempt succeeded.
