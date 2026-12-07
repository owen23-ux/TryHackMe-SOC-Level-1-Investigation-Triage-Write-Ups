
# Wireshark Traffic Analysis — SOC L1 Write-Up

- **Module:** 06 — Network Traffic Analysis
- **High-Level Tactics:** Discovery, Credential Access
- **Verdict:** True Positive (Training Lab Findings)

## 1. Room Summary
Teaches PCAP inspection in Wireshark—using integrity checks, statistics, stream reconstruction, and display filters to spot network discovery, form traffic, and cleartext credentials.

## 2. Step-by-Step Walkthrough
- **Integrity, Stats & Streams:** Checked hashes (`md5sum` and Capture File Properties), HTTP host statistics, Expert Info, and TCP/HTTP streams (`tcp.stream eq 12`).
  - **Reasoning:** Verifying capture integrity and summarizing traffic narrows down large PCAPs before reading payloads.
  - **Flag / Answer:** `[REDACTED]`
- **Display Filters & Credential Review:** Filtered ARP requests (`arp.opcode == 1 && arp.src.hw_mac == 00:0c:29:e2:18:b4`), HTTP form posts (`urlencoded-form matches "client354"`), DHCP hostnames (`dhcp.option.hostname contains "Galaxy"`), and reviewed credentials in `Bonus-exercise.pcap`.
  - **Reasoning:** Targeted protocol and content filters isolate device behavior, submitted form data, and unencrypted logins quickly.
  - **Flag / Answer:** `[REDACTED]`

## 3. Five Ws (Alert Triage)
- **Who:** Local and remote hosts across the lab PCAPs, including `192.168.1.12`, MAC `00:0c:29:e2:18:b4`, and FTP/HTTP clients.
- **What:** ARP request bursts, HTTP POST activity (`/comment.php`), DHCP hostname packets, and cleartext authentication attempts.
- **When:** Timestamps recorded within `Exercise.pcapng`, `dhcp-netbios.pcap`, and `Bonus-exercise.pcap`.
- **Where:** Local network segments and HTTP/FTP traffic streams.
- **Why:** Identify active hosts/devices, inspect web requests, and detect exposed cleartext credentials.

## 4. Verdict + Justification
**True Positive (Training Lab Findings).** The captures clearly show ARP scanning/request patterns, plaintext HTTP form data, and cleartext credentials that demonstrate real network exposure risks.

## 5. Screenshots & Analyst Notes
- `Screenshot (3).jpg` & `Screenshot (4).jpg` — **Analyst Comment:** Filtered ARP requests and URL-encoded POST data to isolate specific host and form activity.
- `Screenshot (5).jpg` & `Screenshot (6).jpg` — **Analyst Comment:** Filtered DHCP hostnames and reviewed extracted FTP/HTTP credentials in the credentials dialog.

## 6. Key Takeaways
- Seeing cleartext credentials directly inside a PCAP reinforces why unencrypted protocols remain high risk.
- In real triage, I would pivot from suspicious MACs/IPs or exposed logins straight into endpoint and firewall logs to verify whether access succeeded.
