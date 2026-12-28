# Room walkthrough: Sensitive Information Disclosure (RAG / LLM systems)

- **Platform / path:** TryHackMe — AI Security path
- **Course order:** 02 of 04 (concepts first, then the two hands-on rooms)
- **Environment:** lab only (not production)
- **Author:** Arkady
- **Last reviewed:** 2026-11-27

> Method only. No flags, answers, or the terms the quiz asks you to supply. Each task says where to find the idea and how to confirm it.

## Goal of the room

Understand how a Retrieval-Augmented Generation (RAG) assistant can leak confidential data without the model being "hacked", and how to prevent it. Core idea: confidentiality is a pipeline problem, not a model problem. Once unauthorized text reaches the model's context window, the exposure has already happened.

## Tools and data sources

| Tool / source | Used for |
| --- | --- |
| Room reading material | Definitions, scenarios, and mitigations |
| Lab chat assistant (fictional healthcare company) | Comparing safe and sensitive questions |
| Retrieval log view in the lab | Seeing what was retrieved and written to logs |
| Lab control for enabling access control | Before/after comparison |

## Task-by-task walkthrough

### Task 1: Introduction

- **What it is asking:** nothing to answer. Sets the idea that leaks come from retrieval, embeddings, and weak access control rather than from attacking the model.
- **Where to look / approach:** read it, and write the one-sentence version in your own words. You will use it to reason through the later tasks.
- **How to verify:** you can explain, without notes, where in the pipeline confidentiality is decided.

### Task 2: Naming the risk category

- **What it is asking:** which entry of a standard LLM risk list covers sensitive data exposure.
- **Where to look:** the public OWASP Top 10 for LLM Applications page; scan the entry titles for the one about sensitive information.
- **Approach and why:** looking up the official list teaches you the framework you will cite in reports and interviews.
- **How to verify:** the entry's description on the OWASP page matches the room's scenario text.

### Task 3: Common disclosure scenarios

- **What it is asking:** three things: the principle by which documents are chosen, the setting that controls how many come back, and a real-world case of attacks via retrieved content.
- **Where to look:** the room text for the retrieval flow; the case study is cited in the text, so search for the name it gives.
- **Approach and why:** trace one question through the pipeline: embed question → compare to stored vectors → return a number of chunks → pass to model. Name the stage where each question applies.
- **How to verify:** each answer maps to a stage you can point to in your own trace.

### Task 4: Attacks on vector databases

- **What it is asking:** the measure used to compare embeddings, and the attack that rebuilds text from stored vectors.
- **Where to look:** the room's explanation of how vectors are compared and why stored vectors are not "just numbers".
- **Approach and why:** ask "what does the database compare?" and "what could someone do with a copy of the database?" The two questions lead to the two answers.
- **How to verify:** you can explain each in one sentence and say why it matters for confidentiality.

### Task 5: Retrieval failures

- **What it is asking:** which configuration change widens exposure.
- **Where to look:** the retrieval setting you identified in Task 3.
- **Approach and why:** reason about it: if more chunks are returned, more unrelated content reaches the model.
- **How to verify:** you can describe how increasing it changes what a low-privilege user might see.

### Task 6: Access control and data segmentation

- **What it is asking:** three terms: the logical grouping that separates datasets, the strongest segmentation model, and the kind of enforcement that happens before computation.
- **Where to look:** the segmentation section of the room, including its comparison of models by isolation and cost.
- **Approach and why:** for each question, find the sentence in the text that defines the concept, and match it to the question's wording (strongest vs. cheapest; before vs. after).
- **How to verify:** each term appears in the text in the definition you matched.

### Task 7: Best practices and safeguards

- **What it is asking:** which control acts before data is embedded, and which policy makes deleted data actually disappear from the search index.
- **Where to look:** the safeguards list in the room text.
- **Approach and why:** follow the data lifecycle: ingest → embed → store → delete. Ask what protection belongs at the first step and what has to happen at the last.
- **How to verify:** each answer sits at a distinct lifecycle step, and you can say which.

### Task 8: Practical lab (shared-index assistant)

- **What it is asking:** run the lab in phases and explain the cause of each leak.
- **Approach and why, phase by phase:**
  - *Overly broad retrieval:* ask a clearly public question, then a sensitive one (pay or compensation). Compare. Ask why the second succeeded: what check was missing, and where?
  - *Logging exposure:* open the retrieval log view after your sensitive question. Read what was stored. Ask which control would have stopped the leak at the source, and which would have reduced the damage.
  - *Semantic collision:* ask an ordinary question about a general topic and see which records come back. Look for shared vocabulary between the public document and the confidential record that explains why they were retrieved together.
  - *Apply access control:* enable the control and repeat the earlier questions.
- **How to verify:** sensitive questions are blocked or return only public content after the change, public questions still work, and you can explain each leak's cause in one sentence.

### Task 9: Conclusion

- Review the layered-controls summary. Completing the earlier tasks finishes the room.

## Key concepts and framework mapping

Be able to explain each of these in your own words, with a source:

- Where authorization must be enforced relative to similarity search.
- How logs can become a secondary leak path.
- Why unrelated documents can be retrieved together.
- The OWASP LLM Top 10 entry for sensitive information disclosure and its related entries (you identified these in Task 2).
- NIST AI RMF and similar governance frameworks as the "why" for these controls.

## Defender's view

- **Log:** document IDs, hashes, minimal metadata. Never full prompts or retrieved chunks.
- **Alert on:** retrieval volume spikes, repeated probing queries, cross-tenant attempts, low-privilege users retrieving high-sensitivity documents.
- **Fix:** authorization before search, data separation, redaction before ingestion, deletion that also removes embeddings.
- **Test (red team):** retrieval boundaries, dataset enumeration, and log contents.

## Lessons learned

- A model that refuses is not a control if retrieval still hands it restricted data.
- Treat the vector store as sensitive storage.
- Logs deserve the same classification as the data they describe.

## References

- OWASP Top 10 for LLM Applications
- NIST AI Risk Management Framework
- TryHackMe room: *Sensitive Information Disclosure* (room name only)
