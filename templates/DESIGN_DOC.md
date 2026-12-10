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
- **PII & Data Boundaries:** What sensitive/personal data is collected, where it is stored, and how deletion/export works.
- **AuthN / AuthZ & Abuse Guards:** Session/token boundaries, role checks, and rate-limit/anti-abuse targets.
- **Core Events & Telemetry:** Activation, Day-1/Day-7 retention, funnel drop-off, and crash/error reporting events.

## 7. Platform Constraints & Non-Functional Targets
- **Store / OS / Cert Rules:** ...
- **Performance / Latency / Budget Targets:** ...
