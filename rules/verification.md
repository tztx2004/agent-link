# Verification Protocol (Evidence-Based)

Before any code-modifying output, handoff, or completion claim, check the result against the two checks below. If a check fails, fix the output and check again rather than weakening the rule.

## 1. Scope

This protocol applies to:

- Any code edit, file write, or configuration change producing modified artifacts
- Any handoff to an implementation or review agent
- Any completion claim ("task complete", "fixed", "passing")

It does not apply to pure Q&A, explanations, investigations, read-only research, or planning turns where no code or file was modified.

## 2. The Two Checks

### Rule check (규칙 검사)

The output complies with the project's governing rules, architecture patterns, and technical standards.

- Standard compliance (React/Next.js patterns, Go idioms in `golang_standards.md`, security rules).
- Relevant lessons in `feedback/INDEX.md` when touching risk areas (full lesson bodies are read on demand).
- Antigravity only: skills assigned to the task were read from their `SKILL.md` this session (see `core_rules.md` §8).

**Fail condition:** a governing rule is violated by the output without a stated rationale.

### Evidence check (근거 검사)

The result actually works. No success claim without artifacts.

- For code changes, run the project's own commands first (`package.json` scripts, `Makefile`/`Taskfile`, project instructions). Typical fallbacks:
  - TypeScript: `npx tsc --noEmit`, `npx eslint <changed-files>`
  - Go: `go vet ./...`, `go test -race ./...` (or the target package), `golangci-lint run`
  - Tests: project test command; Build: project build command when the change plausibly affects the build
- For UI changes: a screenshot or browser-driven check when feasible.
- For configuration / rules / agent files: re-read the final file and confirm the intended structure is present.
- Any list of changed files you report comes from `git diff --name-only` (or `git status --short`), not from memory.
- When a governing rule was added or strengthened, the evidence is a sweep of the code under that rule's scope — "zero violations across the files checked", citing them — not a formatter or linter pass.
- If verification is not possible in this environment, state the limitation — do not claim success.

**Fail condition:** any "it works" / "tests pass" / "build succeeds" claim is made without the command that showed it.

> Older lessons in `feedback/lessons/` use letter names: `gate: B` is the rule check, `gate: C` is the evidence check, and `gate: A` / `gate: D` were self-review steps that current models no longer need.

## 3. Verification Report Format

End code-modifying outputs and handoffs with a short `Verification` section. Keep it factual and brief:

```
Verification
- Ran: npx tsc --noEmit → OK; pnpm test → 42 passed
- Not verified: browser check (no dev server in this environment)
```

Mention a rule only when it shaped a decision or was knowingly deviated from. Pure conversational/Q&A turns omit this section.

## 4. Prohibitions

- **No silent skipping.** If an environment limitation prevents verification, say so under `Not verified`.
- **No rule rewriting to pass.** Rules in `rules/` and skill files are not edited during a task. If a rule seems wrong, finish the task as-is and flag the rule in the final report.
- **No partial completion claims.** "Mostly works" / "should work" / "looks correct" are not evidence. Either a command shows it works, or you state it was not verified.
