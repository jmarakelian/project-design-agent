---
name: market-research
description: Run autonomous, platform-aware market, competitor, topic, and technical constraint research for any software project, saving structured findings to docs/design/RESEARCH.md.
---

# Universal Market, Competitor & Topic Research

Runs an autonomous, evidence-first research pass tailored to the project's `projectDNA` in `.project-design/state.json`.

## Research Tracks (All 4 Required)

Adapt the sources and questions to the project's `medium` and `platforms`:

1. **Market & Demand:**
   - *Games:* Genre/tag demand (Steam, App Store, Google Play, itch.io), typical session lengths, F2P vs. premium price bands, retention/churn patterns.
   - *Web / SaaS / Desktop:* Category demand, willingness-to-pay/pricing tiers, underserved niches, recurring user complaints (Reddit, HN, G2, GitHub issues).
   - *AI Plugins / DevTools:* Ecosystem gaps, developer workflow friction, host platform adoption patterns.
2. **Competitor Teardown (3–5 rivals / reference titles):**
   - For each competitor: positioning, onboarding/first-5-minutes experience, core loop or primary workflow, monetization, standout strengths, and recurring user complaints / 1-star review gaps.
3. **Topic & Domain Context:**
   - Domain terminology, theme/lore authenticity (for games), regulatory/compliance realities (GDPR, COPPA, HIPAA, PCI, accessibility laws), and cultural/genre conventions.
4. **Platform & Technical Constraints:**
   - Store/certification rules (Apple App Store, Google Play, console TRC/lotcheck, Steam Deck verification), OS signing/notarization (macOS/Windows/Linux), performance/memory/FPS budgets, offline/sync expectations, or plugin sandbox/context limits.

## Execution

- Use `search_web` (or delegate parallel tracks to the `market-researcher` subagent) to gather real, current evidence.
- **Evidence Discipline:** Clearly separate **Verified Findings** (with sources/URLs) from **Inferred Opportunities** or **Unverified Assumptions**. Never invent stats or market figures.

## Output (`docs/design/RESEARCH.md`)

Write `docs/design/RESEARCH.md` with:
- Executive Summary & Top 3 Strategic Opportunities
- Market & Demand Landscape
- Competitor Teardown Matrix (Markdown table + key takeaways)
- Topic / Domain Insights
- Platform & Technical Constraints Checklist
- Open Questions / Assumptions to Validate

Add `"docs/design/RESEARCH.md"` to `artifacts` in `.project-design/state.json` and suggest transitioning to `outline` mode when done.
