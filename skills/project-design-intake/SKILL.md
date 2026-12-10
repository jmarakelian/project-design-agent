---
name: project-design-intake
description: Classify any software project idea into its Project DNA (medium, platforms, value loop, business model, maturity) so research and design adapt to games, web/SaaS, desktop apps, AI plugins, CLI tools, or any software product.
---

# Universal Project DNA Intake

Classifies the user's project before deep research or design so every downstream deliverable uses the right domain lens, terminology, and platform constraints.

## The 4 DNA Dimensions

1. **Medium & Platforms:**
   - Examples: `web-app`, `mobile-game` (iOS/Android), `pc-console-game` (macOS/Linux/Windows/Switch/PS5/Xbox), `desktop-app` (macOS/Windows/Linux), `ai-plugin` (Antigravity/IDE/MCP/Browser extension), `cli-devtools`.
2. **Primary Value Loop:**
   - What brings the user/player back? (e.g., *core gameplay loop & progression*, *productivity/creative workflow*, *automation/agentic trigger*, *social/multiplayer interaction*, *utility/data insight*).
3. **Distribution & Business Model:**
   - Examples: `app-store-f2p`, `app-store-premium`, `steam-console-premium`, `saas-subscription`, `open-source`, `marketplace-plugin`, `one-time-license`, `internal-tool`.
4. **Maturity Stage:**
   - `spark` (vague theme/problem), `pivot` ("like X, but for Y"), or `spec-ready` (clear concept needing research/architecture).

## Adaptive Behavior

- **In `spark` or `outline` mode (Interactive):** If the user's prompt leaves 2+ key dimensions unclear (especially platform or value loop), ask **at most 3–4 crisp questions** (or use `ask_question` for clear choices) before locking `projectDNA`.
- **In `research` or `deep-dive` mode (Autonomous):** Infer sensible defaults from the prompt, record them in `.project-design/state.json` under `projectDNA` (marking inferred fields), and proceed immediately without stalling.

## Output & Domain Track Lock

Update `.project-design/state.json` with the populated `projectDNA` object, set `"domainTrack"` to the single matching skill below, and set `"domainLocked": true`:

| `projectDNA.medium` | Locked `domainTrack` Skill |
| :--- | :--- |
| `mobile-game`, `pc-console-game`, `web-game` | `game-design` |
| `web-app`, `desktop-app` | `app-product-design` |
| `ai-plugin`, `cli-devtools` | `plugin-tool-design` |

Each working directory is locked to **one** domain track. If the project also needs a companion surface in a different domain (e.g., a companion website for a game), keep this directory locked to its primary track and use **export design context** (`.project-design/portable-context.json`) to carry the shared vision, pillars, preferences, and decisions into a new project directory.
