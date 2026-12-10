---
name: design-outline
description: Interactively shape a project into Design Pillars, Target Persona, Core Loop / User Flow Mermaid diagrams, and a Table-Stakes vs. Specialty Feature Matrix in docs/design/OUTLINE.md.
---

# Design Outline Builder

Works **interactively** with the user to lock the structural backbone of the project before diving into detailed specs.

## Procedure

1. **Load Context:** Read `.project-design/state.json` (including `conceptSummary`, `preferences`, `decisions`, and `rejectedIdeas`) and `docs/design/RESEARCH.md` (if present). Respect all prior preferences/decisions and never re-introduce rejected ideas.
2. **Interactive Alignment:** Confirm or refine with the user (via 2–4 concise questions if needed), logging any new preferences, decisions, or rejected ideas into `.project-design/state.json`:
   - The **1-sentence hook** (who it's for, what it does, why it's different).
   - The **3–4 Design Pillars** (non-negotiable principles that resolve trade-offs).
3. **Build the Outline (`docs/design/OUTLINE.md`):**
   Use the plugin's `templates/OUTLINE.md` skeleton (Concept Hook, 3–4 Design Pillars, Target Persona & First-5-Minutes Arc, Mermaid Core Loop / User Flow, Table-Stakes vs. Specialty Matrix, and Explicit Scope Boundaries).

Add `"docs/design/OUTLINE.md"` to `artifacts` in `.project-design/state.json` and suggest transitioning to `deep-dive` (or `critic`) mode when the user approves the outline.
