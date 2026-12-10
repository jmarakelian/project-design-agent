---
name: mobile-app-design
description: Domain track for native and cross-platform mobile apps (iOS / Android, non-game). Covers mobile UX, permissions, push/deep-linking, offline sync, and App Store / Google Play compliance.
---

# Mobile App Design Domain Track

Loaded when `projectDNA.medium` is `mobile-app` (non-game iOS/Android utility, consumer, social, or productivity apps). Use alongside `market-research`, `design-outline`, and `design-deep-dive` to inject mobile product depth.

## Domain Lenses

### 1. Mobile UX, Ergonomics & Platform Conventions
- **Thumb-Zone & Navigation:** Bottom tab bars, sheets, swipe/back gestures, one-handed reachability, and respecting iOS Human Interface Guidelines (HIG) vs. Android Material Design.
- **First-Run & Permissions UX:** Delayed, context-triggered permission prompts (notifications, camera, location, contacts) with clear pre-prompt value explanations—never dump all OS dialogs on launch.
- **Empty, Loading & Error States:** Skeletons, pull-to-refresh, optimistic UI, and non-blocking inline recovery.

### 2. Mobile Capabilities & Lifecycle
- **Engagement & Entry Points:** Push notifications (opt-in timing, deep-link targets, quiet hours), Universal Links / App Links, home/lock-screen widgets, and share extensions.
- **Auth & Security:** Biometric unlock (Face ID / Touch ID / BiometricPrompt), passkeys/OAuth, secure keychain/keystore token storage.
- **Offline-First & Sync:** Local cache/DB strategy, queued mutations when offline, conflict resolution, and low-bandwidth/cellular data sensitivity.

### 3. Store, Privacy & Compliance Constraints
- **App Store / Play Store Non-Game Rules:** In-app account deletion requirement (if account creation exists), IAP vs. external payment rules, privacy nutrition labels / Data Safety forms, and ATT (App Tracking Transparency) if applicable.
- **Performance & Battery:** Cold-start budget, background task limits, memory/thermal discipline, and accessibility (Dynamic Type / font scaling, VoiceOver / TalkBack labels, contrast).
