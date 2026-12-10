---
name: design-deep-dive
description: Autonomously produce detailed, platform-specific design specifications (docs/design/DESIGN_DOC.md and docs/design/FEATURE_MATRIX.md) tailored to the project's DNA.
---

# Design Deep-Dive Specification

Works **autonomously** from `.project-design/state.json` (respecting all recorded `preferences`, `decisions`, and `rejectedIdeas`), `docs/design/RESEARCH.md`, and `docs/design/OUTLINE.md` to produce an unambiguous, build-ready design specification. **Do not write application code.**

## Deliverables

### 1. `docs/design/DESIGN_DOC.md`
Include a shared backbone plus sections tailored to `projectDNA.medium`:
- **Shared Backbone:**
  - Vision, Design Pillars, & Target Audience
  - System / Information Architecture (with `mermaid` diagram)
  - Core Mechanics / Core Workflows (step-by-step state transitions, edge cases, failure/empty states)
  - UI / UX / HUD & Accessibility Plan (input parity across target platforms, color/contrast, localization/subtitles)
  - Technical & Platform Constraints (targets, offline/persistence, security/privacy, store/cert compliance)
  - Non-Functional Targets (latency, FPS, bundle/memory budgets, observability)
- **Medium-Specific Modules (include the matching ones):**
  - *Games:* Moment-to-moment feel ("juice"), progression & economy curves, difficulty/pacing, content pipeline, audio/art direction.
  - *Web / SaaS / Desktop:* Data model & entities, auth/permissions, onboarding & empty states, billing/licensing hooks, OS integration (tray, auto-update, signing).
  - *AI Plugins / DevTools:* Trigger & invocation ergonomics, context-budget strategy, tool/MCP contracts, failure & fallback UX, sandboxing/permissions.

### 2. `docs/design/FEATURE_MATRIX.md`
A structured table categorizing every feature by:
- **Category:** `Table-Stakes` vs. `Specialty`
- **Priority:** `MVP` / `V1` / `Post-Launch`
- **Platform Notes:** Any platform-specific differences (e.g., Mac vs. Windows vs. Console vs. Mobile)
- **Acceptance Criteria:** Concrete, testable definition of done

Add `"docs/design/DESIGN_DOC.md"` and `"docs/design/FEATURE_MATRIX.md"` to `artifacts` in `.project-design/state.json` and suggest running `critic` mode to stress-test the spec before `handoff`.
