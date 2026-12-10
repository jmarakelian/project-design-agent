---
name: app-product-design
description: Domain track for websites, SaaS web apps, and desktop applications (macOS/Linux/Windows). Covers information architecture, user flows, data/sync models, onboarding, OS/browser constraints, and accessibility.
---

# App & Web Product Design Domain Track

Loaded when `projectDNA.medium` is `web-app`, `desktop-app`, or `hybrid` with a web/desktop client. Use alongside `market-research`, `design-outline`, and `design-deep-dive` to inject product-engineering depth.

## Domain Lenses

### 1. Information Architecture & Core Flows
- **Primary Navigation & Hierarchy:** Top-level views, workspace/project switching, search/command-palette ergonomics.
- **First-Run & Empty States:** How a brand-new user gets value in under 2 minutes (sample data, guided setup, or zero-config defaults) instead of staring at a blank screen.
- **Error, Loading & Offline States:** Skeletons/optimistic UI, actionable error recovery, retry/conflict resolution.

### 2. Data Model, Sync & State Boundaries
- **Core Entities & Ownership:** Users, workspaces/orgs, primary records, and role-based permissions.
- **Persistence & Sync Strategy:** Local-first vs. cloud-synced, real-time collaboration vs. request/response, export/import & data portability.
- **Monetization & Licensing Hooks:** Free tier limits, subscription/seat model, trial/paywall placement without breaking trust.

### 3. Platform & Distribution Constraints
Adapt explicitly to `projectDNA.platforms`:
- **Web / SaaS:** Responsive breakpoints (mobile, tablet, desktop), auth & session security, SEO/SSR vs. SPA needs, rate limiting, GDPR/cookie/privacy basics.
- **Desktop (macOS / Windows / Linux):** Native vs. cross-platform shell tradeoffs, system tray / menu bar / global shortcuts, auto-update strategy, macOS code-signing & notarization, Windows SmartScreen/MSIX, Linux AppImage/Flatpak/deb packaging, local file-system permissions.

### 4. Accessibility & Quality Targets
- **WCAG Baseline:** Full keyboard navigation & focus management, ARIA/semantic structure, contrast ratios, reduced-motion support.
- **Observability & Performance:** Health checks, structured error logging, target page-load / cold-start budgets.
