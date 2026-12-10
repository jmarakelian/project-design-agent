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
   - **Concept Hook & Design Pillars**
   - **Target User / Player Persona & First-5-Minutes Arc**
   - **Core Loop / Primary User Flow:** A clean `mermaid` (`flowchart TD` or `flowchart LR`) diagram showing the moment-to-moment loop and the longer-term retention/meta loop.
   - **Table-Stakes vs. Specialty Matrix:**
     - *Table-Stakes (Baseline Must-Haves):* Everything users/players expect by default for this `medium` and `platforms` (e.g., save/load, keybinding/controller support, accessibility basics for games; auth, error states, responsive layout for web; clear install/uninstall & permissions for plugins).
     - *Specialty Differentiators (1–3 signature bets):* The unique hooks that make this project worth choosing over rivals.
   - **High-Level Scope Boundaries:** Explicit *In for v1* vs. *Explicitly Out of Scope (Not v1)*.

Add `"docs/design/OUTLINE.md"` to `artifacts` in `.project-design/state.json` and suggest transitioning to `deep-dive` (or `critic`) mode when the user approves the outline.
