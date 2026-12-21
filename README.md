# Leeon Passi · Applied AI Architect

I build AI systems for enterprise service teams. My current work connects ServiceNow workflows to Python services for model routing, human review and evidence retrieval.

I’m especially interested in what happens when a model goes offline, a release lacks evidence or a correct answer applies to the wrong device.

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
