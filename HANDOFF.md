# HANDOFF — task for Claude Code

## Context
You are receiving the complete, tested implementation of the Autonomy Ladder Platform:
eight products from the Agentic Enterprise Transformation framework, built as zero-dependency
static web apps with a shared design system and a cross-referenced demo scenario
(Northwind Mutual Insurance). The work is already committed on branch `main` inside the
git bundle `AutonomyLadderFramework.bundle` sitting next to this file. The repo now carries
its own full context: `CLAUDE.md` (project rules, architecture, sample-data contract) plus
`docs/FRAMEWORK.md` (the Autonomy Ladder framework), `docs/PROPOSITION.md` (commercial
proposition, per-product specs, demo-scenario canon) and the two source .docx strategy
documents. Read `CLAUDE.md` and both docs/*.md after cloning — they are normative.

## Your task
1. Clone the bundle into a working directory:
   `git clone AutonomyLadderFramework.bundle AutonomyLadderFramework && cd AutonomyLadderFramework`
2. Verify the build integrity:
   - `git log --oneline` shows three commits on `main` (code + strategic context + CONTEXT.md)
   - `node --check` passes on `assets/*.js` and every `products/*/app.js`
   - `git ls-files | wc -l` returns 27
3. Point the repo at GitHub and push (ask the user to authenticate if needed):
   `git remote add origin https://github.com/MMODOVAR/AutonomyLadderFramework.git`
   `git push -u origin main`
4. Confirm the push, then open `index.html` locally (or suggest `npx serve .`) so the user
   can click through all eight products and exercise the sample-data controls:
   load scenario / select rows and delete / remove all sample data.

## Guardrails
- Do not restructure, reformat, or "improve" the code before pushing — push the commit as-is.
- If the remote already has commits, do NOT force-push; fetch, rebase onto origin/main, and
  surface any conflict to the user.
- After pushing, treat the repo's `CLAUDE.md` as the source of truth for any further work.

## Suggested next steps to offer the user (after push)
- Decision-graph visualisation (SVG) in Decision Atlas
- Export/import of full platform state as one JSON file
- Ninth module: Ladder Governance Retainer dashboard
- Optional no-dependency JSON-file backend behind the same Store API
