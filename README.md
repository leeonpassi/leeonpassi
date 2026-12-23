# Leeon Passi · Applied AI Architecture

I’m a **Partner Technology Architect at ServiceNow** in Global Partners & Channels. I work with global systems integrators to design agentic workflows and decide where AI can change how they deliver services.

I started in warehouse and transportation systems at **Blue Yonder**, then worked with consulting and technology partners at **Celonis** to build process mining offerings. That experience shapes the question I start with today. When an AI system encounters an exception, who has the evidence and authority to act?

[Connect on LinkedIn](https://www.linkedin.com/in/leeonpassi/) · [Browse my repositories](https://github.com/leeonpassi?tab=repositories)

## [Run a Now Assist partner workshop ↗](https://leeonpassi.github.io/Now-Assist-AI-Agents-list/)

Start with a question your customer can answer. *When a ticket lands in the wrong queue, how long does it take to reach the right team?*

I adapted a [community catalog](https://github.com/vwchen/Now-Assist-AI-Agents-list) into a browser guide for partner teams. Choose one of seven priorities, shortlist workflows and download a brief with next steps and a measure of success. You can use the guide without a ServiceNow instance.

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

I tested the 11 workflows on a development instance with administrator access. For each one, I opened a live record, ran the agent, checked its tool executions and read back the saved recommendation. The apps keep the recommendation in their own scope and leave the source record unchanged. Test access with your intended user roles before a workshop.

If you find a failure, open an issue in the relevant repository with the steps to reproduce it. Please leave out customer data and credentials.
