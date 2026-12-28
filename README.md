# SOC Portfolio

Hands-on security operations work by **Arkady** — investigation write-ups, detections, and study notes toward a Tier 1 / SOC Analyst I role.

This repository is a public portfolio. It is **not** a dump of TryHackMe answers, exam flags, or live exploit code.

- Completed: Google Cybersecurity Professional Certificate (Coursera); TryHackMe Pre Security and SOC Level 1 paths
- In progress: CompTIA Security+ (SY0-701)
- Later (optional): TryHackMe SAL1, Microsoft SC-200

I'm Arkady Farberov, an IT Help Desk and entry-level SOC Analyst candidate based in Cape Coral, FL (trilingual: English, Russian, Spanish), currently building hands-on experience with Microsoft Azure, Microsoft Sentinel, Wireshark, and AI/RAG security labs. Connect with me on [LinkedIn](https://www.linkedin.com/in/arkady-f-42b037122).

## What's in here

| Folder | What you'll find |
| --- | --- |
| `investigations/` | Room walkthroughs and incident-style write-ups from lab investigations (TryHackMe rooms, SOC Simulator, capstones). Methodology and reasoning only — no flags or answer keys. Start with [`investigations/README.md`](investigations/README.md) for the course-ordered index. |
| `detections/` | KQL and Splunk SPL queries, mapped to MITRE ATT&CK, written against **lab or placeholder data**. |
| `templates/` | Incident-report, room-walkthrough, and detection templates used for new write-ups. |
| `projects/` | Built projects, including [Local LLM & Multi-Agent AI Automation Lab](projects/ai-automation-and-local-llm-lab.md) |
| `home-lab/` | Notes on any home or cloud lab (Sentinel, Defender, Splunk, etc.). Keep credentials out. |
| `security-plus-notes/` | Personal Security+ (SY0-701) study notes, keyed to official exam objectives. |
| `bug-bounty/` | Sanitized write-ups of findings **after** the disclosure window. No live exploit steps, no customer data. |

## How to read a write-up

Each incident investigation follows `templates/incident-report.md`; each room walkthrough follows `templates/room-walkthrough.md`. You should be able to see: what alerted, what I checked, how I classified it, whether I would escalate, and why.

Each detection follows `templates/detection.md`. Queries are for learning and interview discussion. They will not run against your production environment as-is.

## Rules I follow in this repo

- No TryHackMe flags, answer lists, or exam-scenario spoilers. TryHackMe forbids publishing answers; write-ups describe **method**, not keys.
- No credentials, API keys, or customer/production data.
- Bug-bounty write-ups are published only after responsible disclosure, and only in sanitized form.
- Placeholder or lab data is labeled as such.

## Suggested first issues for this repo

1. Fill in this README (name, one-paragraph intro, links).
2. Review the four room walkthroughs in `investigations/`, then add one incident write-up from a phishing or SIEM lab (no flags).
3. Add one detection (you can start from `detections/example-failed-logons.md` and then write your own).

## License

Study notes and original write-ups in this repo are for portfolio use. Third-party trademarks (TryHackMe, Splunk, Microsoft, CompTIA, and others) belong to their owners. Lab exercises remain the property of their publishers.
