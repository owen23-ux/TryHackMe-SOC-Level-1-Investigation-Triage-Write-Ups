# Snapped Phish-ing Line — SOC L1 Write-Up

- **Module:** 05 — Phishing Analysis
- **High-Level Tactics:** Initial Access, Credential Access
- **Verdict:** True Positive

## 1. Room Summary
Teaches end-to-end phishing triage from an initial lure email to exposed web infrastructure, local file hashing, and threat intelligence lookups.

## 2. Step-by-Step Walkthrough
- **Email & Attachment Review:** Inspected the message to `zoe.duncan@swiftspend.finance` from an external sender with `Direct Credit Advice.html` attached.
  - **Reasoning:** External financial pretexts paired with HTML attachments commonly indicate credential harvesting.
  - **Flag / Answer:** `[REDACTED]`
- **Exposed Directory & Hash Check:** Checked `/data` and `/data/Update365/` on `kennaroads.buzz`, found `Update365.zip` and `log.txt`, and computed SHA-256 `ba3c15267393419eb08c7b2652b8b6b39b406ef300ae8a18fee4d16b19ac9686`.
  - **Reasoning:** Open directories often leak staging kits and captured credentials, while hashing enables reliable threat intel lookups.
  - **Flag / Answer:** `[REDACTED]`
- **Threat Intelligence Lookup:** Queried the hash on VirusTotal (34/64 detections, 49 files in bundle, phishing/trojan/hacktool tags).
  - **Reasoning:** Multi-vendor detections and archive metadata confirm malicious intent and campaign scope.
  - **Flag / Answer:** `[REDACTED]`

## 3. Five Ws (Alert Triage)
- **Who:** External sender `Accounts.Payable@groupmarketingonline.icu` targeting `zoe.duncan@swiftspend.finance` and other users listed in `log.txt`.
- **What:** Phishing lure (`Direct Credit Advice.html`), exposed `/data/Update365/` directory with `Update365.zip` and `log.txt`, and malicious SHA-256 hash.
- **When:** Email dated `6/29/20, 06:01`; directory and log entries spanning 2020–2023.
- **Where:** Target mailbox (`swiftspend.finance`), web host `kennaroads.buzz` (`/data/Update365/`), and Linux analysis VM.
- **Why:** Harvest login credentials and collect victim connection details.

## 4. Verdict + Justification
**True Positive.** An external lure email, an exposed directory holding a credential log and phishing archive, and 34/64 malicious VirusTotal detections confirm a credential-harvesting campaign.

## 5. Screenshots & Analyst Notes
- `Screenshot 2026-12-01 202853.jpg` — **Analyst Comment:** External sender banner and HTML attachment immediately flag the message for triage.
- `Screenshot 2026-12-01 203822.jpg` & `Screenshot 2026-12-01 203918.jpg` — **Analyst Comment:** Directory listing exposed `log.txt` containing captured login entries.
- `Screenshot 2026-12-01 203450.jpg` & `Screenshot 2026-12-01 203550.jpg` — **Analyst Comment:** Local `sha256sum` matched the VirusTotal record flagged by 34/64 vendors.

## 6. Key Takeaways
- It stood out how easily an unhardened web directory exposed both the phishing kit and stolen credential logs.
- In a real incident, I would immediately coordinate domain/URL blocking, force credential resets and MFA checks for affected users, and avoid opening untrusted HTML files outside an isolated VM.
