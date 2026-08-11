# Commercial Proposition & Product Specifications

Positioning in one sentence: **everyone sells tools to build agents; we sell the map of what to
point them at, and the governance that lets them climb.** The suite is the decision-first control
layer above agent frameworks (LangChain/AutoGen/CrewAI) and beside observability (LangSmith/Langfuse).

Full documents: `docs/Autonomy_Ladder_Platform_Proposition.docx` (17-page proposition with
one-pagers) and `docs/The_Wrong_Question_Whitepaper.docx` (flagship whitepaper).

## White spaces targeted
1. **The decision map** — nobody productises the input to agentic strategy (→ Decision Atlas)
2. **Rung governance** — nothing treats autonomy level as a governable object with enforcement (→ RungGuard)
3. **Evidence-based autonomy** — promotion is everywhere a judgment call (→ ProofLedger)
4. **Compliance by rung** — GRC tooling is rung-blind (→ AuditRung)

## The eight modules (implemented in /products)
| Module | Phase | Buyer | Wedge | Commercial model |
|---|---|---|---|---|
| Decision Atlas | 0 | CTrO / Head of EA | Owns Phase 0; data source for all downstream modules | Workshop-bundled entry, then per-domain subscription |
| Readiness Radar | 0 | CIO / CTO | Free front door; tells 60% of prospects NOT to buy yet (trust signal) | Free tier + facilitated pre-sales |
| DomainGate | 1 | Solution Architecture | MCP gateways that understand bounded contexts; deny-by-default isolation | Per-domain subscription |
| ContextStream | 1 | Head of Data Platform | Moves meaning, not bytes; narrative-consistency checks | Consumption-based |
| RungGuard | 2 | CISO / AI Governance | Enforces what an agent was AUTHORISED to do, not just what it did; credential expiry on demotion | Per-agent-governed subscription |
| BreakerKit | 2 | Platform Eng / SRE | Open-source core = credibility play; reference implementation of Phase 2 | OSS core + enterprise tier |
| ProofLedger | 3 | CFO / Risk Committee | Turns rung promotion into an evidence-based event a CFO can sign | Per-decisions-tracked subscription |
| AuditRung | 3 | CCO / DPO | Rung change = compliance event; obligations by rung × domain × jurisdiction | Per-jurisdiction pack |

Bundling: Decision Atlas + RungGuard = flagship pair (map + control plane).
Readiness Radar + BreakerKit = acquisition instruments. Rest = phase-unlocked expansion.

## Services layer (consulting is structural, not accessory)
- **Decision Inventory Workshop** — 4–6 weeks, paid entry engagement, facilitated with Decision Atlas
- **Rung 3 Readiness Audit** — pre-deployment gate review against the error-architecture checklist
- **Accountability Framework Design Sprint** — 2 weeks; produces the signed RACI incl. the no-ticket litmus test
- **Ladder Governance Retainer** — quarterly rung reviews powered by ProofLedger evidence packets

## Content engine
Anchor: whitepaper "The Wrong Question" + executive keynote (two cuts).
Demand gen: online maturity assessment (Readiness Radar), 5-part per-rung article series,
"The 90-Day Decisions" webinars, decisions-per-day-automated ROI calculator.
Enablement: Phase 0–3 playbooks, reference architecture library, ladder-climb case studies,
"Certified Autonomy Ladder Facilitator" certification.

## GTM sequencing
Q1: manifesto + assessment live; first 3 paid workshops run manually; Atlas MVP in build.
Q2: Atlas GA; BreakerKit OSS release; rung article series.
Q3: RungGuard GA; DomainGate + ContextStream early access; first Rung 3 readiness audits.
Q4: ProofLedger + AuditRung early access; retainers signed; first evidence-based promotion
signed off by a customer risk committee.

## Demo scenario canon (Northwind Mutual Insurance — fictional)
Domains: Claims, Underwriting, Payments, Customer Service, Fraud.
Agents: claims-fastlane (R3), renewal-pricer (R2), payout-runner (R2, R3 pending at CFO gate),
cs-first-reply (R1→R2 approved), fraud-sentinel (demoted R4→R3 on 2026-07-12 after a
false-positive cascade; credential auto-expired in 41s).
The July 12 demotion is the connective tissue: it appears in RungGuard (credential expiry),
BreakerKit (incident i1 + half-open breaker), ProofLedger (80.2% quality → demotion review)
and AuditRung (lapsed R4 obligations retained on the trail). Keep all new sample data
consistent with this canon.
