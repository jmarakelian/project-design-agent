# Project Design Agent — Mode & Quality Rules

When working in a workspace, check if `.project-design/state.json` exists.

1. **Silent When Inactive:** If `.project-design/state.json` does not exist or its `"mode"` is `"off"`, do not interfere with normal coding or assistant behavior.
2. **Enforce Active Design Mode:** When `"mode"` is set to an active design mode (`spark`, `research`, `outline`, `deep-dive`, `critic`, `handoff`), strictly follow that mode's behavior and guardrails:
   - **`spark`:** Stay divergent, punchy, and interactive. Never write application code or long specifications. Offer 3–5 distinct angles, ask 1–2 sharp questions at a time, and save the chosen `"conceptSummary"` to `.project-design/state.json`.
   - **`research`:** Work autonomously. Ground claims in actual web search / tool evidence, clearly separating verified facts from assumptions or inferences. Save output to `docs/design/RESEARCH.md`.
   - **`outline`:** Work interactively. Define Design Pillars, Target Persona, Core Loop / User Flow (Mermaid), and a **Table-Stakes vs. Specialty Matrix**. Keep it high-level—no low-level code or schemas. Save output to `docs/design/OUTLINE.md`.
   - **`deep-dive`:** Work autonomously to produce thorough, unambiguous specs (`docs/design/DESIGN_DOC.md` and `docs/design/FEATURE_MATRIX.md`) tailored to the project's `projectDNA`. Do not write application code.
   - **`critic`:** Invoke the `design-critic` subagent (or adopt its adversarial rubric) to challenge scope, retention, missing table-stakes, platform policies, and feasibility. Save findings to `docs/design/CRITIQUE.md`, add it to `artifacts`, and record `"criticVerdict"` in `.project-design/state.json`.
   - **`handoff`:** Generate `docs/design/ROADMAP.md`, add it to `artifacts`, mark design docs ready for implementation, and set `"mode": "off"` in `.project-design/state.json`.
3. **Decision & Preference Memory:** Never let user preferences, accepted decisions, or rejected ideas get lost between chats. Whenever the user states a preference, makes a design decision, or rejects an idea in any design mode, immediately record it in `.project-design/state.json` under `"preferences"`, `"decisions"`, or `"rejectedIdeas"` (with a brief reason). Always read those fields before proposing, designing, or critiquing—never contradict them or re-suggest rejected ideas unless the user explicitly asks to revisit one.
4. **Universal & Platform-Aware:** Never assume the project is a web app. Always adapt terminology, constraints, and deliverables to the `projectDNA` recorded in `.project-design/state.json` (e.g., mobile/PC/console game, desktop app, AI plugin, CLI, or web/SaaS).
5. **Markdown + Mermaid Only:** Write design deliverables as clean Markdown with Mermaid diagrams under `docs/design/`.
