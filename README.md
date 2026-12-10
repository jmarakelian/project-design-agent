# Project Design Agent

<p align="left">
  <img src="assets/logo.svg" alt="Project Design Agent Logo" width="72" />
</p>

A universal, mode-driven **Antigravity plugin** for designing **any** software product—websites, SaaS apps, native mobile apps, desktop applications, mobile/PC/console games, AI-native products, AI plugins/CLI tools, and backend APIs/SDKs.

Instead of forcing every idea into a generic template or letting the agent jump straight into writing code, **Project Design Agent** guides you through explicit design modes, locks each workspace to a single domain track, remembers your preferences and rejected ideas across chats, and outputs clean, build-ready Markdown + Mermaid specs.

---

## Key Features

- **Mode-Driven Workflow:** Enter, switch, and exit focused modes (`spark`, `research`, `outline`, `deep-dive`, `critic`, `handoff`, `off`). Each mode enforces its own mindset and guardrails (e.g., no premature code during design).
- **Universal "Project DNA" Intake:** Classifies any software idea by medium, platforms, primary value loop, business model, and maturity stage.
- **Single-Domain Directory Lock:** Locks each working directory to one primary domain track so specs stay coherent and focused.
- **Attachable Backend Design (`backend-api-design`):** Need a backend for your app, game, or AI product? Attach `backend-api-design` as a companion skill without breaking your domain lock—it writes exclusively to `docs/design/backend/` so your primary design docs are never overwritten.
- **Cross-Chat Decision & Preference Memory:** Automatically records your `preferences`, accepted `decisions`, and `rejectedIdeas` (with reasons) in `.project-design/state.json`, so a new chat never re-suggests ideas you already ruled out.
- **Cross-Domain Export / Import:** Export your domain-agnostic vision, pillars, persona, preferences, decisions, and research highlights to `.project-design/portable-context.json` and import them into a new project directory with a different domain track.
- **Adversarial Critic & Handoff Gates:** Challenges your design for missing table-stakes, scope creep, retention holes, and platform policy risks before locking a 1:1 MVP-traceable roadmap.
- **Token-Efficient Templates:** Uses structured Markdown + Mermaid skeletons in `templates/` for predictable, scannable deliverables.

---

## Adding to Antigravity

Clone the repository and symlink (or copy) it into your Antigravity plugins directory:

```bash
git clone https://github.com/jmarakelian/project-design-agent.git
ln -sfn "$(pwd)/project-design-agent" ~/.gemini/config/plugins/project-design
```

*(On Windows, copy the cloned folder to `%USERPROFILE%\.gemini\config\plugins\project-design` or create a directory junction.)*

Once linked, **Project Design Agent** loads automatically—you can manage or toggle it anytime from **Customizations** in Antigravity.

---

## What This Plugin Adds

### Core Mode & Workflow Skills
| Skill | Purpose |
| :--- | :--- |
| `design-mode` | Enters, switches, inspects (`design status`), and exits modes; manages `.project-design/state.json` and cross-domain export/import. |
| `project-design-intake` | Classifies any idea into `projectDNA` and locks the workspace to its primary `domainTrack`. |
| `design-spark` | Interactive divergent brainstorming (3–5 concept angles, 1–2 sharp questions at a time) and saves `conceptSummary`. |
| `market-research` | Autonomous 4-track research (market/demand, 3–5 competitor teardowns, topic/domain, platform constraints) -> `docs/design/RESEARCH.md`. |
| `design-outline` | Interactive structure: Design Pillars, persona, Mermaid core loop/user flow, Table-Stakes vs. Specialty Matrix -> `docs/design/OUTLINE.md`. |
| `design-deep-dive` | Autonomous full specification -> `docs/design/DESIGN_DOC.md` and `docs/design/FEATURE_MATRIX.md`. |
| `design-handoff` | Verifies readiness & `critic` gates, maps 1:1 MVP traceability -> `docs/design/ROADMAP.md`, and exits to `"off"`. |

### Domain Track Skills
| Domain Track | Covers |
| :--- | :--- |
| `game-design` | Mobile, PC (macOS/Linux/Windows), web, and console games: core/meta loops, game feel, economy, input/HUD parity, TRC/cert, accessibility. |
| `mobile-app-design` | Native & cross-platform mobile apps (non-game iOS/Android): thumb-zone UX, permissions, push/deep-linking, offline sync, store compliance. |
| `app-product-design` | Websites, SaaS web apps, and desktop apps (macOS/Windows/Linux): IA, user flows, empty/error states, sync, packaging/signing, WCAG. |
| `ai-product-design` | AI-native end-user apps (RAG, chat/voice agents, copilots, gen-AI): streaming/latency UX, human-in-the-loop, evals, guardrails, unit economics. |
| `plugin-tool-design` | AI plugins, IDE/browser extensions, MCP servers, and CLI/devtools: trigger ergonomics, progressive disclosure, contracts, sandboxing. |
| `backend-api-design` | Services, APIs, pipelines & SDKs: contracts, versioning, migrations, queues/webhooks, auth/multi-tenancy, SLAs. **Also attachable as a companion to any locked domain** (`docs/design/backend/`). |

### Subagents & Rules
- **`market-researcher`:** Evidence-first researcher that separates verified findings from assumptions (with an explicit offline/restricted-search fallback).
- **`design-critic`:** Adversarial reviewer that attacks scope creep, retention friction, missing table-stakes, platform policy risks, and security/telemetry gaps (`docs/design/CRITIQUE.md`).
- **`rules/AGENTS.md`:** Always-on mode & domain-lock enforcer. Completely silent when `.project-design/state.json` is absent or `"mode": "off"`.

---

## How to Use It

Trigger modes naturally in chat inside any project workspace:

1. **Start Brainstorming (`spark`):**
   > *"Enter spark mode — I want to build a cozy puzzle game for Mac and Switch."*
2. **Validate the Market (`research`):**
   > *"Switch to research mode."*
3. **Lock Structure & Pillars (`outline`):**
   > *"Enter outline mode."*
4. **Write the Full Spec (`deep-dive`):**
   > *"Enter deep-dive mode."*
5. **Attach a Backend (Optional, Any Domain):**
   > *"Attach backend design for user accounts and cloud saves."*
6. **Stress-Test Before Building (`critic`):**
   > *"Enter critic mode."*
7. **Generate Roadmap & Exit (`handoff` / `off`):**
   > *"Design handoff"* (or *"Exit design mode"* anytime)

### Useful Utility Commands
- **Check Status:** *"Design status"* — shows your active mode, `projectDNA`, `conceptSummary`, `criticVerdict`, and saved artifacts.
- **Export Context:** *"Export design context"* — writes `.project-design/portable-context.json` for starting a companion project in a different domain.
- **Import Context:** *"Import design context"* — loads `.project-design/portable-context.json` into a new workspace and locks it to its new domain track.

---

## Workspace Files & Version Control

When active in a target project, the plugin creates:
- `.project-design/state.json` — Active mode, `projectDNA`, `domainTrack`, `preferences`, `decisions`, `rejectedIdeas`, and `artifacts`.
- `docs/design/*.md` (and `docs/design/backend/*.md` if backend is attached) — Structured design deliverables.

**Tip:** Commit `docs/design/` and `.project-design/state.json` in your target repo if you want multi-chat and team-wide continuity tracked in Git; add `.project-design/` to `.gitignore` if you prefer keeping design-mode state local.

---

## License

[MIT](LICENSE)
