---
name: plugin-tool-design
description: Domain track for AI plugins, IDE/browser extensions, MCP servers, and CLI/developer tools. Covers trigger ergonomics, context budgets, tool contracts, sandboxing/permissions, and packaging.
---

# AI Plugin & Developer Tool Design Domain Track

Loaded when `projectDNA.medium` is `ai-plugin`, `cli-devtools`, or an extension/SDK/MCP project. Use alongside `market-research`, `design-outline`, and `design-deep-dive` to inject developer-experience and agentic-system depth.

## Domain Lenses

### 1. Trigger & Invocation Ergonomics
- **Entry Points:** How the user invokes it—natural-language intent, slash commands, lifecycle hooks, MCP tool calls, or CLI subcommands/flags.
- **Progressive Disclosure:** Keep always-on context/prompts tiny; load heavy instructions, schemas, or references only when needed.
- **Composability:** How outputs pipe into other tools, agents, or scripts (JSON output modes, exit codes, structured markdown artifacts).

### 2. Contracts, State & Context-Budget Discipline
- **Tool / Command Contracts:** Clear input schemas, idempotency, dry-run/preview modes for destructive actions, and concise, actionable error messages.
- **State Persistence:** Where state lives (workspace config vs. global user config vs. ephemeral session state) and how it stays clean under version control.
- **Context & Latency Budgets:** Token footprint of system rules/descriptions, avoiding noisy tool outputs, streaming/async patterns for long-running tasks.

### 3. Trust, Sandboxing & Permissions
- **Least Privilege:** Explicit boundaries on filesystem writes, network access, credential handling (env vars/keychain, never hardcoded or logged), and destructive confirmations.
- **Failure & Fallback Behavior:** Graceful degradation when an API/network/auth check fails, with clear remediation steps.

### 4. Packaging & Distribution
- **Installation & Updates:** Zero-friction install (plugin manifest, Homebrew/npm/pip/cargo, or marketplace listing), versioned schemas, and clean uninstall/disable behavior.
- **Documentation & Discoverability:** Starter prompts/examples, `--help` clarity, and honest capability descriptions.
