# Repository Guidelines

## Branch & Commit Policy

- **Direct Main Commits Allowed**: This repository (`agent-link`) is a personal dotfile and agent configuration repository. Direct commits and pushes to `main` are permitted without creating task branches or pull requests. The global git hook (`git-hooks/_dispatch`) honors this through the repo-local `git config agentlink.allowMain true`, which `install.sh` sets.
- This local rule explicitly overrides the universal branch-checking lesson (`feedback/lessons/2026-07-22-verify-branch-before-commit.md`) for this repository.

## Agents Are Generated

- `team/<name>/` is the single source for every agent: `description.txt`, `prompt.md` (runtime-neutral body), and one header per runtime (`claude.yml`, `agy.yml`, `codex.toml`). An agent targets only the runtimes it has a header for.
- `agents/`, `agy-agents/`, and `codex-agents/` are build outputs. Edit `team/`, then run `scripts/build-agents.sh` and commit both. `scripts/build-agents.sh --check` fails when the outputs are out of date.
- Shared rules go in `rules/`, not in agent prompts. Prompts point to the rule file instead of copying it.
