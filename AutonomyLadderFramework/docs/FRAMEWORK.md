# The Agentic Enterprise Transformation Framework

This document is the strategic context behind every product in this repository.
Claude Code: read this before making product or naming decisions.

## The core reframe
The wrong question: "How do we add AI agents to our systems?"
The right question: "Which decisions in our business currently require humans — and should they?"
An agent is not a feature; it is a delegation of decision-making. Delegation without a map is abdication.

## The Autonomy Ladder (normative for all products)
| Rung | Mode | Operating pattern |
|---|---|---|
| 0 | Human-Led | Humans decide and act; no agent involvement |
| 1 | AI-Assisted Human | Agent drafts/recommends; human makes every decision |
| 2 | Human-in-the-Loop | Agent decides and prepares; human approves before execution |
| 3 | Bounded Autonomy | Agent executes within guardrails; humans handle exceptions |
| 4 | Fully Autonomous | Agent manages end to end; humans set goals and policy |

Placement criteria (each scored, every placement defensible):
1. **Reversibility** — can the decision be undone?
2. **Decision clarity** — is "correct" unambiguous and verifiable?
3. **Blast radius** — how many customers/euros/transactions does one wrong decision touch?

Placement is owned by the **domain**, not the CTO. Rung 3+ requires the C-suite gate.

## Error architecture is a prerequisite, not a feature
Humans fail gracefully; agents fail at machine speed. Before any Rung 3 deployment:
- **Semantic observability** — is the agent still making sense, not just "is the service up"
- **Circuit breakers** — automatic stop conditions per domain, tested before needed
- **Rollback playbooks** — written, rehearsed, scoped per decision type; no rollback path → lower rung
- **Agent incident taxonomy** — Bad decision / Bad data / Bad delegation / Bad bounds

## Governance: ownership mirrors the service
- Domain owns: agent behaviour, prompts, tool contracts, guardrails, outcomes, incident response
- Platform provides: model access, observability, breaker library, audit tooling
- C-suite decides: Rung 3+ approval, accountability framework, risk appetite per rung
- Litmus test: a domain team can change its agent's behaviour **without a ticket to the platform team**
- Demotion must expire credentials immediately (RungGuard implements this)

## Honest current state (60/30/10)
- ~60% of enterprises: substrate not ready (fragmented data, tangled dependencies) → fix foundations first, agents in 12–18 months
- ~30%: sound services, no decision surface → run Decision Inventory now, deploy Rung 1 wins, build error architecture in parallel
- ~10%: ladder-ready → implement the full framework, measure decisions-per-day automated

## Roadmap (phases gate each other)
- **Phase 0 — Decision Inventory** (weeks 1–6): board-level decision map, rung targets
- **Phase 1 — Quick Wins** (months 2–6): Rung 1 in 3+ domains, first trust
- **Phase 2 — Error Architecture** (months 4–9, overlaps deliberately): observability, breakers, rollback
- **Phase 3 — Graduated Autonomy** (month 9+): domains climb on evidence; Rung 3 where value is highest

## Three executive decisions in 90 days
1. Commission the Decision Inventory (business strategy exercise, not IT project)
2. Define the Accountability Framework before any deployment above Rung 1
3. Fund the Error Architecture alongside the quick wins, not after the first incident
