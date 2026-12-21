# Leeon Passi · Applied AI Architecture

I’m a **Partner Technology Architect at ServiceNow** in Global Partners & Channels. I work with global systems integrators to design agentic workflows and decide where AI can change how they deliver services.

I started in warehouse and transportation systems at **Blue Yonder**, then worked with consulting and technology partners at **Celonis** to build process mining offerings. That experience shapes the question I start with today. When an AI system encounters an exception, who has the evidence and authority to act?

These personal projects explore that question in three places — an incident handoff, a release review and a technician’s search for the right repair instructions.

[Connect on LinkedIn](https://www.linkedin.com/in/leeonpassi/) · [Explore my repositories](https://github.com/leeonpassi?tab=repositories)

## Three architecture decisions you can test

### [Where can this incident go?](https://github.com/leeonpassi/sn-incident-router)

A shift lead needs a handoff when a provider is unavailable. The gateway evaluates data classification before selecting a model. Restricted text stays on the local route, even during an outage.

**Try it** — Simulate provider failure and replay the same request. Inspect the circuit breaker, request budget and saved result.

[Routing architecture](https://github.com/leeonpassi/sn-incident-router/blob/main/docs/ARCHITECTURE.md) · [Failure tests](https://github.com/leeonpassi/sn-incident-router/blob/main/test_app.py)

### [Can this release go to review?](https://github.com/leeonpassi/sn-change-review)

A change coordinator needs to know whether a build has a recent rollback rehearsal. Two LangGraph workers evaluate service impact and rollback evidence. Missing evidence pauses the workflow for a reviewer. Change approval stays in ServiceNow.

**Try it** — Restart the service while a review is pending. Submit two decisions and see why only one succeeds.

[State machine](https://github.com/leeonpassi/sn-change-review/blob/main/docs/ARCHITECTURE.md) · [ServiceNow integration](https://github.com/leeonpassi/sn-change-review/blob/main/docs/NOW-SDK.md)

### [Which instruction fits this printer?](https://github.com/leeonpassi/sn-runbook-search)

The same fault code points to different trays on two firmware versions. The search service filters passages before combining BM25 and vector rankings. Each result includes a source revision, exact quote and character offsets.

**Try it** — Compare E17 on v1 and v2, then ask about E99. Inspect when the system declines to answer.

[Retrieval design](https://github.com/leeonpassi/sn-runbook-search/blob/main/docs/ARCHITECTURE.md) · [Evaluation cases](https://github.com/leeonpassi/sn-runbook-search/blob/main/evaluate.py) · [MiniLM results](https://github.com/leeonpassi/sn-runbook-search/blob/main/learned.txt)

## How I validate the work

Each repository pairs a scoped Now SDK application with a containerized FastAPI service. The tests use synthetic data and cover API behavior, state across container replacement and compiled ServiceNow scripts with simulated platform APIs. Live instance validation remains separate.

I welcome issues with reproducible failure cases, especially around access boundaries, recovery and retrieval quality.
