# Elastic Stack: The Basics — SOC L1 Write-Up

- **Module:** 03 — Core SOC Solutions
- **High-Level Tactics:** Discovery, Initial Access (SIEM Querying & Visualization)
- **Verdict:** True Positive (Lab Investigation — Simulated VPN Telemetry)

## 1. Room Summary
Teaches how to query indexed logs in Kibana Discover using Kibana Query Language (KQL), filter fields, and build Lens visualizations to spot top talkers and traffic patterns.

## 2. Step-by-Step Walkthrough
- **Index Exploration (`Discover`):** Loaded the `vpn_connections` index across the Dec 31, 2021 – Feb 2, 2022 window (2,861 hits) and reviewed document fields (`@timestamp`, `Source_ip`, `UserName`, `Source_Country`, `action`).
  - **Reasoning:** Reviewing total hit counts and field mappings establishes a baseline before applying boolean filters.
  - **Flag / Answer:** `[REDACTED]`
- **KQL Filtering & Visualization (`Lens`):** Ran `Source_Country: "United States" AND UserName: "James" OR UserName: "Albert"` (161 hits) and built a Lens pie chart slicing `vpn_connections` by top values of `Source_ip`.
  - **Reasoning:** Combining boolean logic with visual aggregation immediately highlights dominant source IPs (`172.201.60.191` at 9.68%) and user login frequency.
  - **Flag / Answer:** `[REDACTED]`

## 3. Five Ws (Alert Triage)
- **Who:** Users `Phill`, `James`, and `Albert` connecting from source IPs including `143.23.45.158`, `179.205.6.91`, `157.109.0.102`, and `151.164.79.142`.
- **What:** VPN connection and teardown events over TCP port `443`.
- **When:** December 31, 2021 through February 12, 2022.
- **Where:** Elastic index `vpn_connections` (`VPN_Logs`), primarily originating from the United States (`Virginia` and other states).
- **Why:** Identify top-connecting source IPs and isolate specific user activity using KQL and Kibana Lens.

## 4. Verdict + Justification
**True Positive (Training Lab Findings).** KQL boolean queries and Kibana Lens charts successfully isolated target user sessions and ranked the highest-volume source IPs across 2,861 VPN records.

## 5. Screenshots & Analyst Notes
- `elastic_index.jpg` — **Analyst Comment:** Baselined 2,861 hits in `vpn_connections` and inspected individual JSON event fields.
- `elastic_kql.jpg` — **Analyst Comment:** Applied KQL filter for `United States` and users `James`/`Albert`, narrowing results to 161 hits.
- `top_ip.jpg` — **Analyst Comment:** Built a Lens pie chart showing `172.201.60.191` as the top `Source_ip` (9.68% of records).

## 6. Key Takeaways
- Operator precedence matters in KQL (`AND` binds tighter than `OR`), so grouping conditions with parentheses avoids unintended query scope in production hunts.
- Visual breakdowns in Lens make outlier IPs stand out far faster than scrolling raw log tables.
