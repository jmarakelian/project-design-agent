# Project Design Agent

A universal, mode-driven Antigravity plugin for designing **any** software product—websites, SaaS apps, mobile games, PC/console games (Mac, Linux, Windows), desktop applications, AI plugins, CLI tools, and more.

## Design Modes

Switch modes naturally in chat (e.g., *"Enter spark mode"*, *"Switch to research mode"*, *"Exit design mode"*):

| Mode | Style | Purpose | Primary Output |
| :--- | :--- | :--- | :--- |
| `spark` | Interactive | Divergent brainstorming: 3–5 concept angles, twists, and hooks. No code or long specs. | Chosen concept direction |
| `research` | Autonomous | Market demand, 3–5 competitor teardowns, domain/topic & platform constraints. | `docs/design/RESEARCH.md` |
| `outline` | Interactive | Design Pillars, target persona, core loop / user flow Mermaid diagrams, Table-Stakes vs. Specialty Matrix. | `docs/design/OUTLINE.md` |
| `deep-dive` | Autonomous | Full system/mechanics or data model spec, edge cases, UI/HUD specs, MVP vs. V1 scope. | `docs/design/DESIGN_DOC.md`, `docs/design/FEATURE_MATRIX.md` |
| `critic` | Adversarial | Stress-tests the design for scope creep, retention holes, missing table-stakes, and platform risks. | `docs/design/CRITIQUE.md` |
| `handoff` | Autonomous | Locks the design spec, generates an ordered build roadmap, and exits design mode. | `docs/design/ROADMAP.md` |
| `off` | — | Exits design mode and restores normal coding behavior. | Brief status recap |

## State & Artifacts

- **Mode & Project DNA State:** `.project-design/state.json` in your target project workspace.
- **Design Deliverables:** Written as structured Markdown + Mermaid diagrams under `docs/design/`.

## Installing / Using Locally

You can link or copy this directory into `~/.gemini/config/plugins/project-design/` (or load it as a workspace plugin) to activate its skills, rules, and subagents across your projects.
