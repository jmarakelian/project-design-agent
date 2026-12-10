---
name: design-handoff
description: Lock the design specification, generate an ordered implementation roadmap in docs/design/ROADMAP.md, and exit design mode cleanly.
---

# Design Handoff

Transitions the project from design into implementation.

## Procedure

1. **Review Existing Artifacts:** Check `docs/design/RESEARCH.md`, `OUTLINE.md`, `DESIGN_DOC.md`, `FEATURE_MATRIX.md`, and `CRITIQUE.md` (if present). Note any unresolved critical risks from `CRITIQUE.md`.
2. **Generate `docs/design/ROADMAP.md`:**
   - **Milestone 0 — Foundation & Skeleton:** Repo setup, target platform build pipeline, health/smoke check, core state/data layer.
   - **Milestone 1 — Vertical Slice (MVP Core Loop):** Smallest end-to-end playable/usable slice proving the primary value loop.
   - **Milestone 2 — Table-Stakes & Platform Parity:** Baseline must-haves, accessibility, error/empty states, platform-specific polish.
   - **Milestone 3 — Specialty Differentiators & Release Prep:** Signature features, store/distribution prep, QA checklist.
   - Include a `mermaid` dependency/milestone flowchart and clear entry/exit criteria per milestone.
3. **Exit Design Mode:** Update `.project-design/state.json` to set `"mode": "off"` and add `"docs/design/ROADMAP.md"` to `artifacts`.
4. **Handoff Summary:** Present the milestones and remind the user they are now back in normal build mode.
