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
    "domainTracks": [],
    "inferredFields": []
  },
  "conceptSummary": "",
  "preferences": [],
  "decisions": [],
  "rejectedIdeas": [],
  "artifacts": [],
  "criticVerdict": "",
  "updatedAt": "ISO-8601 timestamp"
}
```

> **Artifact Path Convention:** Always store workspace-relative paths in `artifacts` (e.g., `"docs/design/RESEARCH.md"`, `"docs/design/OUTLINE.md"`, `"docs/design/DESIGN_DOC.md"`, `"docs/design/FEATURE_MATRIX.md"`, `"docs/design/CRITIQUE.md"`, `"docs/design/ROADMAP.md"`).

## Procedure

1. **Read Current State:** Check if `.project-design/state.json` exists in the workspace root.
2. **Handle Status Request** (*"design status"*, *"what mode am I in?"*):
   - Report the current `mode`, `projectDNA` (if set), `conceptSummary` (if set), `criticVerdict` (if set), and existing files in `artifacts` / `docs/design/`. Do not change state.
3. **Handle Enter / Switch Mode:**
   - Update `"mode"` and `"updatedAt"` in `.project-design/state.json` (create the file with defaults if missing).
   - If `"projectDNA.medium"` is empty and the user has provided an idea (or is entering `research`/`outline`/`deep-dive`), run `project-design-intake` first to classify the project.
   - Briefly confirm the mode switch in 1 line, then immediately begin executing in that mode (load the corresponding mode skill: `design-spark`, `market-research`, `design-outline`, `design-deep-dive`, `design-handoff`, or invoke `design-critic` for `critic`).
   - Whenever executing `research`, `outline`, or `deep-dive`, also load the matching domain track skill(s) from `projectDNA.domainTracks` / `projectDNA.medium` (`game-design`, `app-product-design`, `plugin-tool-design`).
   - When `critic` mode completes, ensure `"docs/design/CRITIQUE.md"` is added to `artifacts` and `"criticVerdict"` is updated in `.project-design/state.json`.
   - At natural stopping points in a mode, suggest the logical next mode without forcing it.
4. **Handle Exit** (*"exit design mode"*, *"design off"*):
   - Set `"mode": "off"` in `.project-design/state.json`.
   - Summarize the current `projectDNA` and any saved artifacts in `docs/design/`, and confirm normal mode is restored.
