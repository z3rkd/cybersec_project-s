# Incident report: [short title]

- **Date of write-up:** YYYY-MM-DD
- **Lab / source:** e.g. TryHackMe SOC Simulator — Phishing Unfolding (lab only)
- **Environment:** lab / simulator (not production)
- **Author:** Arkady
- **Classification:** True positive / False positive / Benign positive (expected activity)
- **Escalate?** Yes / No

> Do not include TryHackMe flags, answer keys, or exam-scenario solutions. Describe what you checked and why you decided what you decided. If this is a public write-up of a platform lab, keep it to methodology.

## Summary

Three to five sentences: what happened, who or what was involved, and the outcome of your triage.

## 5 Ws

| | |
| --- | --- |
| **Who** | Account, host, or mailbox involved (use lab names only) |
| **What** | Activity observed (for example, a phishing message, a suspicious process, a burst of failed logons) |
| **When** | Time range, with timezone. Be precise. |
| **Where** | Host, network segment, mailbox, cloud app, or SIEM index/table |
| **Why it matters** | Impact if true (credential theft, malware execution, data access, etc.) |

## MITRE ATT&CK

- Tactic:
- Technique (ID and name):
- Procedure (what you actually saw, in your own words):

## Timeline

| Time (timezone) | Event | Source (log, email header, pcap, alert) |
| --- | --- | --- |
| | | |

## Evidence and method

What did you look at, and in what order?

- Alert / ticket details:
- Queries you ran (paste the query, not a flag). Redact anything sensitive. Label lab data.
- Other artifacts (headers, DNS, file hash lookup, pcap filter):
- What would have changed your mind (what a false positive would have looked like):

## Indicators (lab only)

| Type | Value | Notes |
| --- | --- | --- |
| e.g. sender, hash, IP, URL, host, user | placeholder or lab value | |

## Decision

- **Classification and why:**
- **Escalate or close, and why:**
- **Recommended next steps** (contain, reset, block, hunt, or none):

## Lessons

What will you check faster next time? Any gap in the playbook?

## References

- Official docs, MITRE technique pages, or the *name* of a lab room (not a walkthrough that posts answers)
