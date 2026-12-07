# MITRE (ATT&CK, CAR & D3FEND) — SOC L1 Write-Up

- **Module:** 04 — Cyber Defence Frameworks
- **High-Level Tactics:** Persistence, Execution, Privilege Escalation, Defense Evasion
- **Verdict:** True Positive (Framework & Detection Mapping Exercise)

## 1. Room Summary
Teaches how SOC analysts use the MITRE ATT&CK Enterprise Matrix, the MITRE Cyber Analytics Repository (CAR), and MITRE D3FEND to map adversary behaviors to concrete detections and defensive countermeasures.

## 2. Step-by-Step Walkthrough
- **ATT&CK & CAR Analytics Mapping:** Navigated the Enterprise Matrix and examined `CAR-2020-09-001: Scheduled Task - FileAccess` covering Windows Task Scheduler creation under `C:\Windows\Tasks` and `C:\Windows\System32\Tasks`.
  - **Reasoning:** Linking an ATT&CK technique (`Scheduled Task/Job`) to a CAR analytic provides actionable host telemetry criteria for SIEM rules.
  - **Flag / Answer:** `[REDACTED]`
- **D3FEND Countermeasures & Rule Validation:** Explored D3FEND `D3-CRO (Credential Rotation)` and practiced mapping registry defense evasion (`Disable Realtime Monitoring`) to `TA0005` in PicoSecure.
  - **Reasoning:** Pairing detection logic with D3FEND digital artifact relationships bridges alert triage and long-term hardening.
  - **Flag / Answer:** `[REDACTED]`

## 3. Five Ws (Alert Triage)
- **Who:** Adversaries abusing scheduled tasks or attempting to disable endpoint real-time monitoring; defenders mapping controls.
- **What:** Scheduled task file creation events and registry modifications (`Disable Realtime Monitoring = 1`).
- **When:** During simulated detection engineering and framework mapping exercises.
- **Where:** Windows host file paths (`C:\Windows\System32\Tasks`) and `HKEY_LOCAL_MACHINE\SOFTWARE` registry keys.
- **Why:** Achieve persistence/privilege escalation or evade endpoint defenses, countered via structured ATT&CK/D3FEND mapping.

## 4. Verdict + Justification
**True Positive (Framework Mapping Exercise).** Mapping host artifacts directly to ATT&CK tactics (`TA0005`), CAR analytics (`CAR-2020-09-001`), and D3FEND controls (`D3-CRO`) provides clear, repeatable context for SOC escalations.

## 5. Screenshots & Analyst Notes
- `Screenshot 2026-11-18 203429.jpg` — **Analyst Comment:** Reviewed ATT&CK Enterprise tactics from Reconnaissance through Credential Access.
- `Screenshot 2026-11-18 203157.jpg` — **Analyst Comment:** Examined `CAR-2020-09-001` host file-creation logic for Windows Scheduled Tasks.
- `Screenshot 2026-11-18 203110.jpg` — **Analyst Comment:** Mapped D3FEND `D3-CRO` (Credential Rotation) relationships to mitigate stolen credential reuse.
- `Screenshot 2026-11-20 212121.jpg` — **Analyst Comment:** Validated a registry modification detection rule mapped to Defense Evasion (`TA0005`).

## 6. Key Takeaways
- Including ATT&CK technique IDs and D3FEND recommendations in escalation tickets makes Tier 2 handoffs much clearer.
- CAR analytics serve as a great starting point when writing custom Sysmon or SIEM rules for Windows persistence.
