# Cyber Kill Chain, Unified Kill Chain & Pyramid of Pain — SOC L1 Write-Up

- **Module:** 04 — Cyber Defence Frameworks
- **High-Level Tactics:** Reconnaissance, Initial Access, Command and Control, Exfiltration
- **Verdict:** True Positive (Threat Modeling & Indicator Prioritization Exercise)

## 1. Room Summary
Teaches how to structure intrusions across the Lockheed Martin Cyber Kill Chain and the Unified Kill Chain (`In`, `Through`, `Out`), and how to prioritize indicators using David Bianco's Pyramid of Pain.

## 2. Step-by-Step Walkthrough
- **Pyramid of Pain Classification:** Ordered detection indicators from trivial (`Hash values`, `IP addresses`, `Domain Names`) up to high-impact (`Network/Host Artifacts`, `Tools`, `TTPs`).
  - **Reasoning:** Blocking hashes or IPs is fast, but detecting adversary TTPs forces attackers to rebuild their entire playbook.
  - **Flag / Answer:** `[REDACTED]`
- **Kill Chain Stage Mapping:** Mapped attacker actions across the 7 stages of the Cyber Kill Chain and the 18 phases of the Unified Kill Chain (`Initial Foothold`, `Network Propagation`, `Action on Objectives`).
  - **Reasoning:** Recognizing where an alert sits in the kill chain determines urgency and containment scope.
  - **Flag / Answer:** `[REDACTED]`

## 3. Five Ws (Alert Triage)
- **Who:** Simulated threat actors conducting reconnaissance, delivery, lateral propagation, and exfiltration.
- **What:** Multi-stage attack behaviors and indicators across all six tiers of the Pyramid of Pain.
- **When:** Assessed across sequential attack lifecycle phases.
- **Where:** Perimeter, internal network segments, and target endpoints.
- **Why:** Break the intrusion chain early and prioritize durable behavioral detections over easily rotated IOCs.

## 4. Verdict + Justification
**True Positive (Framework Exercise).** Correctly classifying indicators by adversary pain level and intrusion stage ensures SOC analysts focus containment on root behaviors rather than disposable hashes alone.

## 5. Screenshots & Analyst Notes
- `Screenshot 2026-11-18 202837.jpg` — **Analyst Comment:** Completed the Pyramid of Pain tier classification from Hash Values up to TTPs.
- `Screenshot 2026-11-18 202919.jpg` & `Screenshot 2026-11-18 202948.jpg` — **Analyst Comment:** Mapped attacker actions across the Cyber Kill Chain and Unified Kill Chain phases.

## 6. Key Takeaways
- Relying solely on file hashes or IP blocks is temporary; pairing IOC blocks with TTP-level SIEM rules creates lasting defense.
- The Unified Kill Chain expands nicely on lateral movement (`Through`), which is critical for internal SOC investigations.
