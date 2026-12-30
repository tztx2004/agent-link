# Agent Handoff Protocol

## 📡 Communication Channel

When the task has a ticket file, record handoffs under its "Handoff History".

## 🛠️ Handoff Format

When passing work between agents, include:

<handoff to="TARGET_AGENT">
<task_id>TICKET-ID</task_id>
<action_required>What the next agent needs to do, with acceptance criteria</action_required>
<context_provided>Relevant files, findings, decisions, and the Verification section so far</context_provided>
</handoff>

## 🔄 Workflow Loop

1. **Orchestrator** decides: do it directly, or hand off to one or more specialists (`core_rules.md` §3).
2. **Specialist** implements and verifies its own work.
3. **Specialist → Code Reviewer** only for high-risk changes or when review was requested; the reviewer reviews the diff and verifies the requirements in one pass.
4. **Code Reviewer → caller**: FAIL returns the findings for a focused fix; PASS comes with the Korean final report.
5. **Orchestrator → User**: final report and, if there are changes to commit, the commit review packet.
6. **Orchestrator → Retrospective**: on an explicit user correction or the same check failing twice, so a durable lesson can be recorded in `feedback/`. One-off failures are not recorded.
