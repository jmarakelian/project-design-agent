---
name: design-mode
description: Enter, switch, inspect, or exit Project Design modes (spark, research, outline, deep-dive, critic, handoff, off). Use whenever the user asks to enter/exit a design mode, switch design phases, or check design status.
---

# Design Mode Controller

Manages the active design mode for the current workspace by reading and updating `.project-design/state.json`.

## Supported Modes

- `spark` — Interactive divergent brainstorming (3–5 concept angles, twists, no code/long specs).
- `research` — Autonomous market, competitor, topic, and platform constraint research (`docs/design/RESEARCH.md`).
- `outline` — Interactive structure: Design Pillars, persona, core loop / user flow Mermaid diagram, Table-Stakes vs. Specialty Matrix (`docs/design/OUTLINE.md`).
- `deep-dive` — Autonomous full specification tailored to `projectDNA` (`docs/design/DESIGN_DOC.md`, `docs/design/FEATURE_MATRIX.md`).
- `critic` — Adversarial review via `design-critic` subagent (`docs/design/CRITIQUE.md`).
- `handoff` — Generates `docs/design/ROADMAP.md` and exits to `"off"`.
- `off` — Exits design mode and restores normal coding behavior.

## State File Schema (`.project-design/state.json`)

```json
{
  "mode": "spark",
  "projectDNA": {
    "title": "",
    "medium": "",
    "platforms": [],
    "valueLoop": "",
    "businessModel": "",
    "maturity": "",
    "domainTrack": "",
    "domainLocked": false,
    "backendAttached": false,
    "inferredFields": []
  },
  "conceptSummary": "",
  "importedFrom": "",
  "preferences": [],
  "decisions": [],
  "rejectedIdeas": [],
  "artifacts": [],
  "criticVerdict": "",
  "updatedAt": "ISO-8601 timestamp"
}
```

> **Artifact Path Convention:** Always store unique workspace-relative paths in `artifacts` (deduplicate if re-running a mode, e.g., `"docs/design/RESEARCH.md"`, `"docs/design/OUTLINE.md"`, `"docs/design/DESIGN_DOC.md"`, `"docs/design/FEATURE_MATRIX.md"`, `"docs/design/CRITIQUE.md"`, `"docs/design/ROADMAP.md"`).

## Procedure

1. **Read Current State:** Check if `.project-design/state.json` exists in the workspace root.
2. **Handle Status Request** (*"design status"*, *"what mode am I in?"*):
   - Report the current `mode`, `projectDNA` (if set), `conceptSummary` (if set), `criticVerdict` (if set), and existing files in `artifacts` / `docs/design/`. Do not change state.
3. **Handle Enter / Switch Mode:**
   - Update `"mode"` and `"updatedAt"` in `.project-design/state.json` (create the file with defaults if missing).
   - If `"projectDNA.medium"` is empty and the user has provided an idea (or is entering `research`/`outline`/`deep-dive`), run `project-design-intake` first to classify the project.
   - Before entering `critic`, confirm at least `docs/design/OUTLINE.md` or `docs/design/DESIGN_DOC.md` exists (otherwise prompt to run `outline` or `deep-dive` first). Before completing `handoff`, run `design-handoff`'s readiness and traceability gates.
   - Briefly confirm the mode switch in 1 line, then immediately begin executing in that mode (load the corresponding mode skill: `design-spark`, `market-research`, `design-outline`, `design-deep-dive`, `design-handoff`, or invoke `design-critic` for `critic`).
   - Whenever executing `research`, `outline`, or `deep-dive`, load **only** the locked `projectDNA.domainTrack` skill (`game-design`, `mobile-app-design`, `app-product-design`, `ai-product-design`, `plugin-tool-design`, or `backend-api-design`). If `projectDNA.domainLocked` is `true` and the user asks to design for a different domain type, explain that this workspace is locked to `<domainTrack>` and offer to run **export** so they can continue in a new project directory—**with one exception:** `backend-api-design` may be attached as a companion skill (*"attach backend design"* -> sets `"backendAttached": true`), writing exclusively to `docs/design/backend/` so primary domain files are never overwritten.
   - When `critic` mode completes, ensure `"docs/design/CRITIQUE.md"` is added to `artifacts` and `"criticVerdict"` is updated in `.project-design/state.json`.
   - At natural stopping points in a mode, suggest the logical next mode without forcing it.
4. **Handle Export (*"export design context"*, *"design export"*):**
   - Write `.project-design/portable-context.json` containing **only** domain-agnostic, transferable context from `state.json` and `docs/design/`:
     - `title`, `conceptSummary`, `targetPersona`, `designPillars`, `preferences`, `decisions` (filtered to non-platform-specific ones), `rejectedIdeas`, and `researchHighlights`.
     - Exclude `medium`, `platforms`, `domainTrack`, and platform-specific specs/roadmaps.
   - Tell the user the file is ready to copy into a new project directory and import with *"import design context"*.
5. **Handle Import (*"import design context"*):**
   - If the workspace already has `.project-design/state.json` with `"domainLocked": true`, confirm with the user before overwriting or merging.
   - Read `.project-design/portable-context.json` (or a path provided by the user), populate `projectDNA.title`, `conceptSummary` (including imported `targetPersona`, `designPillars`, and `researchHighlights` summary), `preferences`, `decisions`, `rejectedIdeas`, and `importedFrom`, then run `project-design-intake` to lock the new workspace into its new `domainTrack`.
6. **Handle Exit** (*"exit design mode"*, *"design off"*):
   - Set `"mode": "off"` in `.project-design/state.json`.
   - Summarize the current `projectDNA` and any saved artifacts in `docs/design/`, and confirm normal mode is restored.
