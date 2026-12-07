
# Network Security & Traffic Analysis Basics — SOC L1 Write-Up

- **Module:** 06 — Network Traffic Analysis
- **High-Level Tactics:** Discovery, Command and Control (Network Visibility & Sensor Placement)
- **Verdict:** True Positive (Lab Architecture & Traffic Capture Exercise)

## 1. Room Summary
Teaches the core sources of network visibility—logs, full packet capture (PCAP), and network statistics—and how strategic network tap placement determines which internal and external conversations a SOC can observe.

## 2. Step-by-Step Walkthrough
- **Network Tap Placement & Packet Tracing:** Evaluated network topology diagrams to place a passive `TAP` at the optimal chokepoint, verified device IP/MAC mappings, and monitored captured packets in the Packet Tracer panel.
  - **Reasoning:** Placing a tap on a single leaf link misses north-south or east-west traffic; positioning it at the central aggregation/gateway link maximizes visibility without disrupting traffic flow.
  - **Flag / Answer:** `[REDACTED]`

## 3. Five Ws (Alert Triage)
- **Who:** Internal network endpoints and gateway devices communicating across the lab topology.
- **What:** Network packet flows captured via strategic passive TAP placement.
- **When:** Real-time packet trace window during Scenario 1 and Scenario 2 exercises.
- **Where:** Aggregation/gateway link between internal hosts and external network segments.
- **Why:** Ensure complete packet visibility for accurate alert triage and incident reconstruction.

## 4. Verdict + Justification
**True Positive (Training Lab Exercise).** Correct sensor placement captured full inter-device communication, demonstrating how visibility gaps directly impact SOC detection coverage.

## 5. Screenshots & Analyst Notes
- `Screenshot 2026-12-04 201907.jpg` — **Analyst Comment:** Reviewed exercise objectives and placed the network TAP at the central chokepoint to capture device traffic.

## 6. Key Takeaways
- Before troubleshooting why a SIEM or IDS missed an attack, verify sensor and tap placement to rule out visibility blind spots.
- Combining lightweight flow statistics with targeted full packet capture balances storage cost and forensic depth.
