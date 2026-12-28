# Local LLM & Multi-Agent AI Automation Lab

- **Author:** Arkady Farberov
- **Date:** 2026-12-11
- **Focus:** Local AI deployment, multi-agent workflow orchestration, and AI-assisted SOC training

## Overview

This project documents my hands-on work running local Large Language Models (LLMs) for private security research, coordinating a multi-agent AI production pipeline, and applying AI assistants safely inside SOC training workflows.

## 1. Local LLM Deployment (LM Studio)
- **Goal:** Run security research and analysis locally without sending sensitive notes or lab outputs to third-party cloud APIs.
- **Setup:** Deployed **LM Studio** as a local inference server and tested open-weight models (including `Qwen2.5-VL` variants) for local prompt workflows and technical troubleshooting.
- **Why it matters for IT & Security:** Understanding local model hosting, API endpoints, hardware limits, and data privacy boundaries is increasingly important as organizations adopt internal AI tools while preventing sensitive data leakage.

## 2. Multi-Agent AI Workflow Orchestration
- **Goal:** Design a structured, role-separated pipeline of specialized AI agents that can take a topic from research to verified, published output with human-in-the-loop review and strict cost controls.
- **Real-world deployment:** Coordinated a multi-agent team powering the educational finance YouTube channel **@ThePlainMoneyBrief**, splitting work across dedicated roles:

```mermaid
flowchart LR
    TS[Trend Scout<br/>Topic Research] --> SW[Script Writer<br/>Drafting]
    SW --> FC[Fact-Check Agent<br/>Primary-Source Verification]
    FC --> VP[Voice & Visual Producer<br/>Media Production]
    VP --> QA[Review & Approval Gate<br/>Human / Manager Sign-Off]
    QA --> PUB[Publisher & Analytics<br/>Scheduling + Metrics]
```

- **Operational controls built in:**
  - **Separation of duties:** Drafting, fact-checking, and publishing are split so unverified output cannot go live automatically.
  - **Primary-source verification:** Every factual claim is checked before production.
  - **Cost & rate-limit governance:** Scheduled run windows and hard spend caps prevent runaway API/credit usage.

## 3. AI in SOC Training Workflows
- Helped introduce **Claude AI** into **LOG(N) Pacific** SOC training workflows to accelerate log explanation, documentation drafting, and triage study while keeping verification and judgment human-led.

## Security & Governance Lessons Learned
- **Prompt & data boundaries:** Never feed credentials, private keys, or unredacted sensitive data into untrusted prompts or external tools.
- **Verification over trust:** Treat AI-generated commands, KQL/SIEM queries, and research summaries as drafts until verified against primary sources or tested in a lab.
- **Human-in-the-loop for irreversible actions:** Publishing, sending external messages, or modifying production configurations should always pass an explicit approval gate.
