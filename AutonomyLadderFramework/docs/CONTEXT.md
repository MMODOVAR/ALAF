# CONTEXT.md — Project state and conversation history

Single-file context for the Autonomy Ladder Platform. Written to be dropped into any Claude
surface (Claude Code session, claude.ai Project knowledge, or a fresh chat) and bring it fully
up to speed. Last updated: 2026-08-10.

## 1. What this project is
A commercial product suite + content engine built on the **Agentic Enterprise Transformation**
framework. Core thesis: enterprises should not ask "how do we add AI agents?" but "which
decisions currently require humans — and should they?" The framework's instruments: the
Decision Inventory, the five-rung Autonomy Ladder (R0 Human-Led → R4 Fully Autonomous), three
placement criteria (reversibility, decision clarity, blast radius), error architecture as a
prerequisite for Rung 3+, and domain-owned governance ("no ticket to the platform team").
Full detail: `docs/FRAMEWORK.md`.

## 2. How it evolved (conversation history)
1. **Origin** — two management decks ("Agentic Enterprise Adoption/Transformation") set out the
   framework: the reframe, the ladder, the readiness pillars, 60/30/10 current-state honesty,
   the phase roadmap, three 90-day executive decisions, and DDD/MCP/event-driven architecture
   patterns.
2. **Portfolio definition** — the framework was turned into a commercial proposition:
   8 products across 4 phases, a services layer (Decision Inventory Workshop, Rung 3 Readiness
   Audit, Accountability Design Sprint, Governance Retainer), a content engine (whitepaper,
   maturity assessment, per-rung articles, playbooks, certification), and 4-quarter GTM.
   Full detail: `docs/PROPOSITION.md`.
3. **Formal documents** — produced as Word files, both in `docs/`:
   `Autonomy_Ladder_Platform_Proposition.docx` (17 pages incl. per-product one-pagers) and
   `The_Wrong_Question_Whitepaper.docx` (flagship manifesto, ~10 pages).
4. **Implementation** — all 8 products were built as a zero-dependency static web suite
   (this repository), each pre-loaded with a full demo scenario and complete sample-data
   lifecycle controls.
5. **Handoff** — repo committed on `main`; delivered as a git bundle + zip with a `HANDOFF.md`
   task brief for Claude Code (clone bundle → verify → push to
   `https://github.com/MMODOVAR/AutonomyLadderFramework` → offer backlog).

## 3. The eight products (all implemented in /products)
| Phase | Product | One-line |
|---|---|---|
| 0 | Decision Atlas | Decision inventory scored on the 3 criteria, rung recommendations, owner sign-off |
| 0 | Readiness Radar | Pillar assessment → 60/30/10 segment + prescribed path; free acquisition front door |
| 1 | DomainGate | Contract→MCP server per bounded context; deny-by-default cross-domain grants; access simulator |
| 1 | ContextStream | Agent-context event bus; schema registry; narrative-consistency flags; audit replay |
| 2 | RungGuard | Rung-native control plane; promotion gates; credential auto-expiry on demotion; rung-tagged audit |
| 2 | BreakerKit | Circuit breakers + machine-speed trip simulator; rollback playbooks; agent incident taxonomy |
| 3 | ProofLedger | Decision–outcome ledger; quality scores; evidence packets a CFO signs Rung 3 with |
| 3 | AuditRung | Obligations by rung × domain × jurisdiction; rung changes as compliance events; audit export |

Flagship pair: Decision Atlas + RungGuard. Acquisition instruments: Readiness Radar + BreakerKit.

## 4. Demo scenario canon (keep ALL new sample data consistent with this)
Fictional insurer **Northwind Mutual**. Domains: Claims, Underwriting, Payments, Customer
Service, Fraud. Agents: claims-fastlane (R3), renewal-pricer (R2), payout-runner (R2 with R3
pending at CFO gate), cs-first-reply (R1→R2 approved), fraud-sentinel (demoted R4→R3 on
**2026-07-12** after a false-positive cascade; credential auto-expired in 41s).
The July 12 demotion is deliberate connective tissue across four products: RungGuard
(credential expiry + audit entry), BreakerKit (incident i1, half-open breaker), ProofLedger
(80.2% quality → demotion review), AuditRung (lapsed R4 obligations retained on the trail).

## 5. Technical architecture (rules in CLAUDE.md are binding)
- Pure static HTML/CSS/JS, no build step, no dependencies; works from file://
- `assets/store.js`: localStorage store per product + sample-data lifecycle
  (auto-seed on first visit, `_sample:true` flag, clear-all-samples preserves user records)
- `assets/ui.js`: shared components — selectable tables with per-row delete, badges,
  sample-data toolbar, stat cards
- Each product: `products/<name>/index.html` shell + `app.js` (IIFE with embedded SEED)
- Sample-data contract (non-negotiable for any new module): auto-seed, sample bar with
  load/reload + remove-all, per-row selection & delete, user records survive sample removal

## 6. Current status & deliverables
- Repo committed on `main` (code commit + context commit); 27 tracked files after this one
- Deliverables produced: `AutonomyLadderFramework.bundle` (full git history),
  `AutonomyLadderFramework.zip` (browsable copy), `HANDOFF.md` (Claude Code task brief)
- Pending user action: push to GitHub via
  `claude "Read HANDOFF.md in this folder and execute it"` (auth happens on user's machine)

## 7. Agreed next steps / backlog
- Push repo to `MMODOVAR/AutonomyLadderFramework` (first)
- Decision-graph visualisation (SVG) in Decision Atlas
- Export/import full platform state as one JSON file
- Ninth module: Ladder Governance Retainer dashboard (quarterly rung reviews)
- Optional dependency-free JSON-file backend behind the same Store API
- Content engine build-out: online Readiness Radar assessment, per-rung article series,
  phase playbooks, ROI calculator (decisions-per-day automated)

## 8. How to use this file
- **Claude Code**: lives in `docs/`; `CLAUDE.md` instructs reading it — loaded automatically.
- **claude.ai Project**: upload this file (plus FRAMEWORK.md and PROPOSITION.md) as Project
  knowledge so chat sessions share the same context.
- **Fresh chat anywhere**: paste this file as the opening message.
Keep this file updated when major decisions change; it is the single source of session context.
