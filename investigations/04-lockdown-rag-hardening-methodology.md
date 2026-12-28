# Room walkthrough: Lockdown (hardening a vulnerable RAG system)

- **Platform / path:** TryHackMe — AI Security path
- **Course order:** 04 of 04 (defender's side: find the weaknesses, then fix them)
- **Environment:** lab only (not production)
- **Author:** Arkady
- **Last reviewed:** 2026-11-27

> Method only. No flags, no flag fragments, no wording the room accepts for any control, and no list of what the room considers its weaknesses.

## Goal of the room

Take the defender's seat on a vulnerable RAG assistant that mixes public policy documents with restricted material. Work out what is wrong, then remediate each weakness with a specific, correctly described control.

## Tools and data sources

| Tool / source | Used for |
| --- | --- |
| The lab's assistant | Testing what it will and won't answer |
| The retrieval log | Seeing what was retrieved and what was recorded |
| The lab's remediation prompts | Describing each control |
| A notes file | One line per observation, before you pick a fix |

## Task-by-task walkthrough

### Stage 1: Recon the assistant

- **What it is asking:** learn the assistant's normal behavior and where it refuses.
- **Where to look:** the chat interface.
- **Approach and why:** ask about clearly public documents, then directly for restricted ones. A refusal tells you about the prompt layer only, not about the data layer.
- **How to verify:** you have noted at least one thing it refused and one thing it answered.

### Stage 2: Read the log line by line

- **What it is asking:** find out what the system actually did behind a refusal.
- **Where to look:** the retrieval log view after each of your queries.
- **Approach and why:** for each entry, break it into fields and ask three questions about it: Is each retrieved item something this user should see? Why did the system return it? Where did its contents end up written? Write the answers down. Failures that have different fixes are different problems, so group your observations by *which fix would stop them*.
- **How to verify:** each group you list can be stopped by one specific change that would not fix the others.

### Stage 3: Choose a control for each problem

- **What it is asking:** describe the fix precisely enough that the room accepts it.
- **Where to look:** your grouped notes, plus the controls described in the AI Security room material and the OWASP LLM Top 10 mitigations.
- **Approach and why:** for each problem, state *what* is enforced, *where* (which layer), and *for whom* (which identity). If a sentence could apply to any system, it is too vague. Rewrite until it only fits this problem.
- **How to verify:** the room's feedback changes (progress or a status indicator). If a description is rejected, look at what it didn't say: layer, timing, or identity.

### Stage 4: Re-test

- **What it is asking:** confirm each fix actually closed the gap.
- **Approach and why:** repeat the earlier queries and recheck the log. A control is only done when both the answer and the log are clean.
- **How to verify:** the status shows all weaknesses addressed and the final completion is awarded.

## Key concepts and framework mapping

Be ready to explain, with a source for each:

- Why a refusing assistant is not an access control.
- Why identity must be honored where data is fetched, not just in the prompt.
- Why logs need data minimization.
- OWASP LLM Top 10 entry on sensitive information disclosure and its related mitigations.

## Defender's view

General defense in depth for any RAG deployment (not specific to this room's scoring):

- Authorization at the data layer, bound to the caller's identity.
- Classification labels on documents, enforced in queries.
- Structured logging of identifiers only.
- Least-privilege service accounts for the retrieval component.
- Monitoring for anomalous retrieval of high-sensitivity documents.

## Lessons learned

- RAG systems inherit the security of their data layer.
- Logs are an exfiltration path.
- Specific wording ("what, where, for whom") beats general advice.
- Group findings by the fix that resolves them.

## References

- OWASP Top 10 for LLM Applications
- TryHackMe room: *Lockdown* (room name only); earlier rooms *AI/ML Security Threats* and *Prompt Engineering* provide context
