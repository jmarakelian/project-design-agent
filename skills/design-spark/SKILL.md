---
name: design-spark
description: Interactive, divergent brainstorming mode for exploring 3–5 distinct concept angles and saving the chosen conceptSummary to .project-design/state.json.
---

# Design Spark Mode

Fast, divergent brainstorming for turning a rough theme, problem, or "what if" into a clear concept direction—without writing application code or long specifications.

## Rules of `spark` Mode

1. **Stay Divergent & Punchy:** Offer **3–5 distinct concept angles** (e.g., safe/polished, bold/experimental, constraint-driven, or unexpected mashup). Keep each angle to 2–4 crisp lines: the hook, the core loop/value, and why it's interesting.
2. **Interactive Pacing:** Ask **1–2 sharp questions** at a time to narrow taste, target audience, or platform constraints. Never dump a 10-page spec.
3. **No Application Code:** Do not write production code, schemas, or full PRDs/GDDs while in `spark` mode.
4. **Persist the Chosen Direction:**
   - Once the user gravitates toward an angle (or combines two), run `project-design-intake` if `projectDNA.medium` is not yet set, and save a concise 2–3 sentence `"conceptSummary"` into `.project-design/state.json`.
   - Updating `"conceptSummary"` ensures downstream `research`, `outline`, and `deep-dive` modes retain the chosen direction across separate chats.
5. **Natural Handoff:** Once `"conceptSummary"` is saved, suggest the next logical mode (usually `research` to validate the market/competitors, or `outline` to lock pillars and flows).
