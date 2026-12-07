# Splunk: The Basics — SOC L1 Write-Up

- **Module:** 03 — Core SOC Solutions
- **High-Level Tactics:** Discovery, Initial Access (Log Triage & SIEM Querying)
- **Verdict:** True Positive (Lab Investigation — Simulated VPN Log Triage)

## 1. Room Summary
Teaches the core architecture of Splunk Enterprise—ingesting local data sources, navigating the Search & Reporting app, filtering events with Search Processing Language (SPL), and extracting JSON fields during log triage.

## 2. Step-by-Step Walkthrough
- **Log Ingestion (`Add Data`):** Uploaded `VPN-logs-1663593355154.json` into Splunk Enterprise and verified event indexing.
  - **Reasoning:** Confirming proper source type parsing (`_json`) ensures key-value fields like `Source_ip` and `UserName` are searchable.
  - **Flag / Answer:** `[REDACTED]`
- **Field & Country Filtering (`SPL`):** Queried `index=* VPN_logs | search Source_Country="China" OR Source_Country="Canada"` (279 events) and pivoted on specific IPs (`index=* VPN_logs | search Source_ip="107.0.234.127"`, 12 events).
  - **Reasoning:** Narrowing high-volume VPN logs by geographic origin and source IP isolates anomalous login sessions quickly.
  - **Flag / Answer:** `[REDACTED]`

## 3. Five Ws (Alert Triage)
- **Who:** VPN users observed in `VPN_Logs` (including `Penny` and `Frank`) and external source IPs (`39.78.152.65`, `107.0.234.127`).
- **What:** VPN connection lifecycle events (`action="built"` and `action="teardown"`) over TCP port `443`.
- **When:** Event timestamps spanning January 2022 (`2022-01-20T19:04:51` through `2022-01-31T16:29:45`).
- **Where:** Splunk index `VPN_Logs`, host `ip-10-10-40-195`, originating from China, Canada, and the United States (Hawaii).
- **Why:** Baseline user VPN activity and practice filtering cross-border or single-IP connection spikes.

## 4. Verdict + Justification
**True Positive (Training Lab Findings).** Ingested JSON telemetry accurately surfaced distinct user sessions, geographic anomalies, and connection states (`built` vs. `teardown`) when filtered with targeted SPL queries.

## 5. Screenshots & Analyst Notes
- `ingest_logs.png` — **Analyst Comment:** Selected `VPN-logs-1663593355154.json` via Splunk Add Data to ingest raw VPN telemetry.
- `splunk_or_kql.png` — **Analyst Comment:** Filtered `VPN_Logs` by `Source_Country` (`China` OR `Canada`), returning 279 matching events.
- `splunk_kql.png` & `splunk_logs.jpg` — **Analyst Comment:** Pivoted on `Source_ip="107.0.234.127"` (12 events) and inspected parsed JSON fields (`UserName`, `action`, `source_state`).

## 6. Key Takeaways
- Specifying the exact `index` and `sourcetype` early keeps SPL searches fast as log volume scales.
- In a live SOC, I would correlate foreign VPN `built` events against HR travel schedules and MFA challenge logs before escalating.
