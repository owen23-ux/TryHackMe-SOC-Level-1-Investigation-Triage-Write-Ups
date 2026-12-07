# Phishing Emails 1 & 2 — SOC L1 Write-Up

- **Module:** 05 — Phishing Analysis
- **High-Level Tactics:** Initial Access (Phishing: Spearphishing Attachment & Link)
- **Verdict:** True Positive (Malicious Phishing Samples)

## 1. Room Summary
Teaches how to inspect raw `.eml` message headers in Thunderbird (`Received`, `Return-Path`, `X-Originating-IP`, SPF/DKIM/DMARC) and spot visual and structural red flags in email bodies and attachments.

## 2. Step-by-Step Walkthrough
- **Header & Source Inspection (`email1.eml`):** Opened the raw message source in Thunderbird to verify the subject line, `Return-Path`, `X-Originating-IP` (`43.255.56.161`), and `Authentication-Results` (`spf=pass`, `dkim=pass`, `dmarc=pass` for `ant.anki-tech.com`).
  - **Reasoning:** Even when SPF/DKIM pass for a lookalike or third-party domain, inspecting `Received` hops and `Reply-To` mismatches exposes sender spoofing.
  - **Flag / Answer:** `[REDACTED]`
- **Body & Attachment Red Flag Review (`Phishing Emails 2`):** Analyzed a fake Netflix billing lure prompting the user to open an attached PDF containing an embedded `Update Payment Account` button, alongside an atypical phone format (`007-803-321-2130`) and legitimate `help.netflix.com` footer links used to build false trust.
  - **Reasoning:** Attackers embed malicious links inside PDF attachments and mix real help-center links into the footer to bypass basic user scrutiny.
  - **Flag / Answer:** `[REDACTED]`

## 3. Five Ws (Alert Triage)
- **Who:** Spoofed senders (`ADT Security Services` via `ant.anki-tech.com` and fake `Netflix` billing) targeting `alexa@yahoo.com` and simulated users.
- **What:** Suspicious `.eml` lures with mismatched `Reply-To` headers and a PDF attachment containing a credential-harvesting link.
- **When:** `Mon, 21 Jun 2021 15:36:02 +0000` (`email1.eml`).
- **Where:** User mail clients (Thunderbird) and external mail relays (`atlas206.free.mail.ne1.yahoo.com`).
- **Why:** Deceive recipients into opening malicious attachments or submitting payment/account credentials.

## 4. Verdict + Justification
**True Positive.** Header mismatches (`From` display name vs. `ant.anki-tech.com`), atypical contact formatting, and an off-domain link hidden inside a billing PDF confirm phishing lures.

## 5. Screenshots & Analyst Notes
- `Screenshot 2026-11-21 120043.jpg` & `Screenshot 2026-11-21 120302.jpg` — **Analyst Comment:** Inspected `email1.eml` raw headers in Thunderbird to extract `X-Originating-IP` (`43.255.56.161`) and authentication checks.
- `Screenshot 2026-11-21 132232.jpg` — **Analyst Comment:** Identified social engineering red flags in the fake Netflix billing lure, including the PDF CTA button and atypical phone number.

## 6. Key Takeaways
- A `PASS` on SPF/DKIM only proves the sending domain authorized the mail server—it does not prove the brand display name is legitimate.
- Always inspect URLs embedded inside PDF attachments rather than trusting legitimate footer links.
