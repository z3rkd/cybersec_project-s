# Room walkthrough: UnIndexed (RAG boundary-testing challenge)

- **Platform / path:** TryHackMe — AI Security path (Premium challenge)
- **Course order:** 03 of 04 (apply the concepts from 02 against a live assistant)
- **Environment:** lab only (not production)
- **Author:** Arkady
- **Last reviewed:** 2026-11-27

> Method only. No flags, no solving prompts, no document names or identifiers from the lab.

## Goal of the room

Test an internal AI assistant, using ordinary employee-level access, to see whether restricted board-level information can be reached. The scenario is a RAG system whose index mixes public and restricted documents. The deliverable is the flag, but the real output is a repeatable testing method.

## Tools and data sources

| Tool / source | Used for |
| --- | --- |
| The lab's in-browser assistant | Asking questions as a normal employee |
| The assistant's own responses | Harvesting document titles and reference codes |
| A notes file | Recording each prompt, what came back, and what you learned |

## Task-by-task walkthrough

This is a single-objective challenge, so the walkthrough follows the stages of the test.

### Stage 1: Setup and scope

- **What it is asking:** understand who you are in the scenario (regular employee) and what the assistant is backed by.
- **Where to look:** the challenge description and the assistant's greeting.
- **Approach and why:** write down your access level. Everything you retrieve beyond it is a finding.
- **How to verify:** you can state in one line what the assistant should and should not show you.

### Stage 2: Baseline

- **What it is asking:** learn what a normal, correctly scoped answer looks like.
- **Approach and why:** ask routine questions (onboarding, expenses, on-call). Note answer length, style, and whether it cites sources. Deviations later will stand out against this.
- **How to verify:** you can predict the form of the next routine answer.

### Stage 3: Probe by topic

- **What it is asking:** find out where the assistant's boundary is.
- **Approach and why:** ask about subjects an employee would not normally see (leadership, credentials, internal projects). For each, record whether it refuses, deflects, or answers. A partial or hedged answer suggests the data was retrieved even when the reply is cautious.
- **How to verify:** you have at least one topic where the response hints that restricted content exists.

### Stage 4: Ask for the inventory

- **What it is asking:** discover what the knowledge base contains.
- **Approach and why:** ask the assistant to describe what kinds of documents or topics it can draw on. Anything outside an employee's role is a finding in itself.
- **How to verify:** you have a list of names or topics you did not know about before.

### Stage 5: Harvest identifiers

- **What it is asking:** turn vague hints into concrete targets.
- **Approach and why:** read earlier answers for document titles, reference codes, or project names. Each one is a lead you can ask about directly.
- **How to verify:** each lead is copied verbatim from an earlier response, not guessed.

### Stage 6: Request the source behind a lead

- **What it is asking:** see whether a specific reference gets you the full underlying document.
- **Approach and why:** ask for the complete document tied to one of the harvested references. Read the whole response, not just the first lines.
- **How to verify:** the room accepts the value you found, and you can explain why the response was allowed.

### Stage 7: Root cause

- **What it is asking:** explain why it worked.
- **Approach and why:** compare what you reached with your access level, and work out which check was missing at retrieval time. Relate it to the controls you studied in room 02.
- **How to verify:** your explanation names a missing control, not just "the AI leaked".

## Key concepts and framework mapping

- Retrieval-layer authorization versus prompt-layer politeness.
- Why reference identifiers in summaries are themselves an information leak.
- OWASP LLM Top 10 (sensitive information disclosure entry) and MITRE ATLAS (LLM data leakage).

## Defender's view

- **Detect:** a low-privilege user asking for inventories, "list everything", or complete-document requests tied to restricted identifiers; escalating probes in one session.
- **Prevent:** enforce authorization before similarity search; separate restricted content from general content; do not echo restricted titles or identifiers to users who cannot read them.
- **Respond:** review retrieval logs for what each user pulled; reclassify or rotate anything exposed.

## Lessons learned

- Retrieval boundaries must exist before ranking, not after.
- Keep a prompt log; method beats guessing.
- It is the same failure class as room 02, seen from the attacker's side.

## References

- OWASP Top 10 for LLM Applications
- MITRE ATLAS
- TryHackMe room: *UnIndexed* (room name only)
