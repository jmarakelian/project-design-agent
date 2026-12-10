---
name: design-deep-dive
description: Autonomously produce detailed, platform-specific design specifications (docs/design/DESIGN_DOC.md and docs/design/FEATURE_MATRIX.md) tailored to the project's DNA.
---

# Design Deep-Dive Specification

Works **autonomously** from `.project-design/state.json` (respecting all recorded `preferences`, `decisions`, and `rejectedIdeas`), `docs/design/RESEARCH.md`, and `docs/design/OUTLINE.md` to produce an unambiguous, build-ready design specification. **Do not write application code.**

## Deliverables

Use the plugin's `templates/DESIGN_DOC.md` and `templates/FEATURE_MATRIX.md` skeletons to produce:

### 1. `docs/design/DESIGN_DOC.md`
Fill the shared backbone (Vision, System/IA Mermaid diagram, Core Mechanics/Workflows & Edge Cases, UI/UX/HUD & Accessibility, Security/Privacy/Telemetry, Platform Constraints & Non-Functional Targets) plus the matching domain-track sections from `projectDNA.domainTrack`. If `"backendAttached": true`, also produce `docs/design/backend/BACKEND_DESIGN.md` and `docs/design/backend/BACKEND_FEATURE_MATRIX.md` and add them to `artifacts`.

### 2. `docs/design/FEATURE_MATRIX.md`
Categorize every feature with a unique ID (`F-01`, `F-02`, ...), `Table-Stakes` vs. `Specialty`, priority (`MVP` / `V1` / `Post-Launch`), platform notes, and testable acceptance criteria.

Add `"docs/design/DESIGN_DOC.md"` and `"docs/design/FEATURE_MATRIX.md"` to `artifacts` in `.project-design/state.json` and suggest running `critic` mode to stress-test the spec before `handoff`.
