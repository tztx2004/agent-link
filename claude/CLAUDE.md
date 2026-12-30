# Agent-link Governing Rules

These are imported so every session — with or without `--agent orchestrator`, and after compaction — starts with the rules loaded instead of depending on a manual Read. Domain rules (`react_patterns.md`, `golang_standards.md`, `fsd.md`, …) stay on demand via the paths referenced in `core_rules.md` and the agent files.

@~/.config/agent-link/rules/core_rules.md
@~/.config/agent-link/rules/verification.md
@~/.config/agent-link/feedback/INDEX.md

# Agent Development

When creating or modifying agents, use the `agent-development` skill. In agent-link, agents are edited in `team/<name>/` and generated with `scripts/build-agents.sh` — never edit `agents/`, `agy-agents/`, or `codex-agents/` directly.

# File Naming Convention

- `.tsx` files: PascalCase (e.g., `UserCard.tsx`, `AuthModal.tsx`)
- `.ts` files: camelCase (e.g., `useUser.ts`, `fetchOrders.ts`)

# Language

Always respond in Korean.

# Skill Usage

The superpowers plugin injects a "using-superpowers" instruction at session start that says to invoke a skill whenever there is even a 1% chance it applies. That threshold is overridden here: invoke a skill when the task clearly matches its description, and handle simple questions, small edits, and lookups directly without a skill. Process skills (brainstorming, systematic-debugging, TDD, writing-plans) are for work where their process adds value — new features, real bugs, multi-step plans — not for every turn. Project instructions (AGENTS.md / CLAUDE.md) take precedence over a skill's workflow when they conflict.
