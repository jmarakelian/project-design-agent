---
name: game-design
description: Domain track for mobile, PC (macOS/Linux/Windows), and console games. Covers core/meta loops, game feel, progression & economy, input/HUD parity, platform certification, and accessibility.
---

# Game Design Domain Track

Loaded when `projectDNA.medium` is a game (`mobile-game`, `pc-console-game`, `web-game`, or `hybrid` with a game component). Use alongside `market-research`, `design-outline`, and `design-deep-dive` to inject game-specific depth.

## Domain Lenses

### 1. Core Loop, Meta-Loop & Game Feel
- **Moment-to-Moment (30-second loop):** Primary verbs (move, aim, craft, match, command), immediate feedback ("juice": hitstop, screen shake, audio cues, particle/animation timing), and failure/recovery state.
- **Session Loop (5–30 minutes):** Run/level structure, save/checkpoint cadence, and session end reward.
- **Meta-Loop (Days–Months):** Unlockables, narrative/world progression, mastery depth, or social/leaderboard hooks.

### 2. Progression, Economy & Balance
- **Resource Sources & Sinks:** Currencies, stamina/energy (if F2P), crafting materials, XP curves, and inflation/grind guards.
- **Pacing & Difficulty:** Onboarding tutorialization (show-don't-tell first 60 seconds), skill ceiling vs. accessibility floor, and dynamic/selectable difficulty or assist modes.

### 3. Platform, Input & HUD Parity
Adapt explicitly to every platform in `projectDNA.platforms`:
- **Mobile (iOS/Android):** Touch ergonomics (thumb zones, virtual stick vs. tap/swipe), portrait vs. landscape, battery/thermal budgets, offline play, and App Store / Google Play IAP/privacy rules.
- **PC (macOS/Linux/Windows):** Keyboard+Mouse & full controller parity, ultrawide/aspect-ratio scaling, graphics settings menu, macOS Apple Silicon / Metal / notarization, Linux/Steam Deck verification (1280×800 readability).
- **Console (Switch/PS5/Xbox):** Controller-only navigation (no cursor traps), safe-area HUD margins, docked vs. handheld text size, achievement/trophy hooks, and platform TRC/lotcheck basics (save-data corruption handling, suspend/resume, controller disconnect).

### 4. Accessibility & Audio/Art Direction
- **Baseline Accessibility:** Full input remapping, subtitle sizing/background, colorblind-safe indicators (shape + color, never color alone), toggleable screen shake/flash.
- **Art & Audio Direction:** Visual readability rules (silhouette, foreground/background contrast) and audio hierarchy (SFX feedback vs. ambient/music ducking).
