# Design Specification: <Project Title>

> **Medium:** `<medium>` | **Platforms:** `<platforms>` | **Domain Track:** `<domainTrack>`

## 1. Vision, Pillars & Target Audience
- Concise summary aligned with `OUTLINE.md` and `.project-design/state.json`.

## 2. System / Information Architecture
```mermaid
flowchart TD
  Client["Client / Surface"] --> Core["Core Logic / Loop"]
  Core --> State["Persistence / State"]
```

## 3. Core Mechanics / Core Workflows
- **Primary Flow:** Step-by-step transitions.
- **Edge Cases, Empty & Failure States:** ...

## 4. Domain-Specific Spec
> Include only the sections relevant to `projectDNA.domainTrack` (e.g., Game Feel & Economy, Mobile Lifecycle & Permissions, AI Evals & Unit Economics, App IA & Sync, or Plugin Triggers & Contracts).

## 5. UI / UX / HUD & Accessibility
- **Input & Screen Parity:** ...
- **Accessibility Baseline:** ...

## 6. Security, Privacy & Telemetry
- **Auth / Data Boundaries:** ...
- **Core Events / Metrics:** ...

## 7. Platform Constraints & Non-Functional Targets
- **Store / OS / Cert Rules:** ...
- **Performance / Latency / Budget Targets:** ...
