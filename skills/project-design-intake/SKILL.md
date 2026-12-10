---
name: project-design-intake
description: Classify any software project idea into its Project DNA (medium, platforms, value loop, business model, maturity) so research and design adapt to games, web/SaaS, desktop apps, AI plugins, CLI tools, or any software product.
---

# Universal Project DNA Intake

Classifies the user's project before deep research or design so every downstream deliverable uses the right domain lens, terminology, and platform constraints.

## The 4 DNA Dimensions

1. **Medium & Platforms:**
   - Examples: `web-app`, `mobile-app` (iOS/Android non-game), `desktop-app` (macOS/Windows/Linux), `mobile-game` (iOS/Android), `pc-console-game` (macOS/Linux/Windows/Switch/PS5/Xbox), `web-game`, `ai-product` (RAG/agents/copilot/gen-AI app), `ai-plugin` (Antigravity/IDE/MCP/Browser extension), `backend-api` (services/APIs/pipelines/SDKs), `cli-devtools`.
2. **Primary Value Loop:**
   - What brings the user/player back? (e.g., *core gameplay loop & progression*, *productivity/creative workflow*, *automation/agentic trigger*, *social/multiplayer interaction*, *utility/data insight*).
3. **Distribution & Business Model:**
   - Examples: `app-store-f2p`, `app-store-premium`, `steam-console-premium`, `saas-subscription`, `open-source`, `marketplace-plugin`, `one-time-license`, `internal-tool`.
4. **Maturity Stage:**
   - `spark` (vague theme/problem), `pivot` ("like X, but for Y"), or `spec-ready` (clear concept needing research/architecture).

## Adaptive Behavior

- **In `spark` or `outline` mode (Interactive):** If the user's prompt leaves 2+ key dimensions unclear (especially platform or value loop), ask **at most 3–4 crisp questions** (or use a structured choice tool if available) before locking `projectDNA`.
- **In `research` or `deep-dive` mode (Autonomous):** Infer sensible defaults from the prompt, record them in `.project-design/state.json` under `projectDNA` (marking inferred fields), and proceed immediately without stalling.

## Output & Domain Track Lock

Update `.project-design/state.json` with the populated `projectDNA` object, set `"domainTrack"` to the single matching skill below, and set `"domainLocked": true`:

| `projectDNA.medium` | Locked `domainTrack` Skill |
| :--- | :--- |
| `mobile-game`, `pc-console-game`, `web-game` | `game-design` |
| `mobile-app` | `mobile-app-design` |
| `web-app`, `desktop-app` | `app-product-design` |
| `ai-product` | `ai-product-design` |
| `ai-plugin`, `cli-devtools` | `plugin-tool-design` |
| `backend-api` | `backend-api-design` |

Each working directory is locked to **one** domain track. If the project needs a backend alongside a client/game/AI product, you can attach `backend-api-design` as a companion skill (`"backendAttached": true`, writing to `docs/design/backend/`). For any other companion surface in a different domain (e.g., a marketing website for a game), keep this directory locked to its primary track and use **export design context** (`.project-design/portable-context.json`) to start a new project directory.
