---
name: design-handoff
description: Lock the design specification, verify critic/MVP readiness, generate an ordered implementation roadmap in docs/design/ROADMAP.md, and exit design mode cleanly.
---

# Design Handoff

Transitions the project from design into implementation—only after passing readiness and traceability gates.

## Procedure

1. **Pre-Handoff Readiness Gates:**
   - **Required Docs Check:** Confirm `docs/design/DESIGN_DOC.md` and `docs/design/FEATURE_MATRIX.md` exist (or at minimum `docs/design/OUTLINE.md` for a lightweight project). If missing, do **not** exit design mode—tell the user which mode (`outline` or `deep-dive`) to run first.
   - **Critic Verdict Gate:** Check `criticVerdict` in `.project-design/state.json` and `docs/design/CRITIQUE.md`:
     - If `critic` has not been run yet, recommend running `critic` mode first (or get explicit user confirmation to skip).
     - If `criticVerdict` is `"Major Rethink Needed"` or `CRITIQUE.md` has unresolved **Critical Blockers**, **pause handoff** and list the blockers. Proceed only after the blockers are resolved or the user explicitly waives them (log any waiver in `decisions`).
   - **Backend Companion Check:** If `"backendAttached": true`, ensure `docs/design/backend/BACKEND_DESIGN.md` and `BACKEND_FEATURE_MATRIX.md` are included and generate/sync `docs/design/backend/BACKEND_ROADMAP.md`.

2. **Generate `docs/design/ROADMAP.md` (with 1:1 MVP Traceability):**
   - **Milestone 0 — Foundation & Skeleton:** Repo setup, target platform build pipeline, health/smoke check, core state/data layer.
   - **Milestone 1 — Vertical Slice (MVP Core Loop):** Smallest end-to-end playable/usable slice proving the primary value loop.
   - **Milestone 2 — Table-Stakes & Platform Parity:** Baseline must-haves, accessibility, error/empty states, platform-specific polish.
   - **Milestone 3 — Specialty Differentiators & Release Prep:** Signature features, store/distribution prep, QA checklist.
   - Include a `mermaid` dependency/milestone flowchart and clear entry/exit criteria per milestone.
   - **MVP Traceability Check:** Verify every `MVP` row in `docs/design/FEATURE_MATRIX.md` maps to a specific milestone above (zero orphaned MVP items).

3. **Exit Design Mode:**
   - Update `.project-design/state.json` to set `"mode": "off"` and add `"docs/design/ROADMAP.md"` (plus `"docs/design/backend/BACKEND_ROADMAP.md"` if `backendAttached` is `true`) to `artifacts`.
   - Present the milestones, any waived risks, and confirm the workspace is back in normal build mode.
