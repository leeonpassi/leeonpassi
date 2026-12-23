# Leeon Passi

**Partner Technology Architect at ServiceNow** · [LinkedIn](https://www.linkedin.com/in/leeonpassi/) · [All repositories](https://github.com/leeonpassi?tab=repositories)

I work with global systems integrators to design AI services their teams can deliver and support. I started in warehouse and transportation systems at Blue Yonder, then helped partners build process mining offerings at Celonis. Both roles taught me to look closely at handoffs. When a ticket changes hands, what does the next person need to know?

I use these personal projects to test answers in code.

## Where to start

- **Exploring a use case?** [Open the ServiceNow AI agent catalog](https://leeonpassi.github.io/Now-Assist-AI-Agents-list/). Search by task, persona or workflow, then check roles and release documentation. Brazil opens by default. I extended [vwchen’s original list](https://github.com/vwchen/Now-Assist-AI-Agents-list) with release comparisons and editable offline copies. [View my fork](https://github.com/leeonpassi/Now-Assist-AI-Agents-list).
- **Building a demo?** Pick a role in the ServiceNow table below. The links go straight to the native ServiceNow apps.
- **Studying agent design?** Explore the [applied AI labs](#applied-ai-labs) for examples of retrieval, checkpoints and human review.

## Applied AI labs

| Project | What to look for |
| --- | --- |
| [Smart Claims Lab](https://github.com/leeonpassi/smart-claims-lab) | How a LangGraph workflow pauses for a reviewer and resumes from a checkpoint. |
| [Loan Underwriting Copilot](https://github.com/leeonpassi/loan-underwriting-copilot) | How an educational lending example combines document retrieval with deterministic checks. |
| [Flowise catalog assistant](https://github.com/leeonpassi/ornativa-flowise) | How a conversational assistant retrieves relevant products with FAISS. |

## Try a workflow in ServiceNow

These are personal projects built with the Now SDK, native ServiceNow AI Agents and Now Assist. Each link opens the installation guide and XML update set. Use a development instance with the required plugins, permissions and records.

| Who’s working? | What do they need to decide? | App |
| --- | --- | --- |
| Dispatch lead | Which team resolved similar incidents? | [Incident Router](https://github.com/leeonpassi/sn-incident-router/tree/main/agentic) |
| Change manager | What evidence is missing before the advisory board meets? | [Change Review](https://github.com/leeonpassi/sn-change-review/tree/main/agentic) |
| Field technician | Which procedure should I check before the site visit? | [Runbook Search](https://github.com/leeonpassi/sn-runbook-search/tree/main/agentic) |
| Contact center supervisor | Which moment in the call deserves a coaching review? | [Voice AI Assurance](https://github.com/leeonpassi/sn-voice-ai-assurance/tree/main/agentic) |
| Customer support specialist | What coverage can I confirm for the customer? | [Entitlement Evidence](https://github.com/leeonpassi/sn-entitlement-evidence/tree/main/agentic) |
| Escalation coordinator | What does the next team need for this escalation? | [Agent Interoperability Hub](https://github.com/leeonpassi/sn-agent-interoperability-hub/tree/main/agentic) |
| Knowledge editor | Which expiring article should I revise first? | [Editorial Replay](https://github.com/leeonpassi/sn-editorial-replay/tree/main/agentic) |
| Data steward | Which missing account link or date should I investigate? | [Enterprise Data Intelligence](https://github.com/leeonpassi/sn-enterprise-data-intelligence/tree/main/agentic) |
| AI reliability analyst | Where did this workflow first need intervention? | [Agent Assurance Studio](https://github.com/leeonpassi/sn-agent-assurance-studio/tree/main/agentic) |
| Engineering lead | How does this run compare with recent execution times? | [Autonomous Engineering Benchmark](https://github.com/leeonpassi/sn-autonomous-engineering-benchmark/tree/main/agentic) |
| AI release manager | Do recent outcomes support a wider rollout? | [Agent Release Gate](https://github.com/leeonpassi/sn-agent-release-gate/tree/main/agentic) |

### How I test the apps

I tested the 11 workflows on a development instance with administrator access. For each one, I opened a live record, ran the agent, checked its tool executions and read back the saved recommendation. The apps keep the recommendation in their own scope and leave the source record unchanged. Test access with your intended user roles before a demo.

If you find a failure, open an issue in the relevant repository with the steps to reproduce it. Please leave out customer data and credentials.

## Learning and automation

My [21-week agentic AI course notes and notebooks](https://github.com/leeonpassi/agentic-ai-course) document what I’ve tried as I learned. I also built two tools for keeping up with ServiceNow. [Daily Brief](https://github.com/leeonpassi/sn-daily-brief) turns RSS feeds into subscriber digests, and [YouTube Newsletter](https://github.com/leeonpassi/sn-youtube-newsletter) curates videos for further study.

<details>
<summary>Reference forks I study</summary>

These projects belong to their original authors. I keep forks for comparison and learning.

- **Evaluation and development** · [BrowserGym](https://github.com/leeonpassi/BrowserGym) · [Jev decision checks](https://github.com/leeonpassi/my-name-jev) · [Agent-to-agent retrieval](https://github.com/leeonpassi/a2a-xcc-via-autonmous-engineer)
- **Data integration** · [Workflow Data Fabric](https://github.com/leeonpassi/WorkflowDataFabric) · [Type A edition](https://github.com/leeonpassi/WorkflowDataFabric-TypeA) · [School 360](https://github.com/leeonpassi/school_360_palantir)
- **Learning experiences** · [AI Learning Day](https://github.com/leeonpassi/AILearningDay) · [Handwave](https://github.com/leeonpassi/handwave)

</details>
