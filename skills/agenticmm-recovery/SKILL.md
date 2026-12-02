---
name: agenticmm-recovery
description: Reconcile AgenticMM state after an interruption, uncertain external action, or recorded role handoff, including scheduler reconciliation before retrying a submission.
---

# AgenticMM recovery

Apply this skill within the existing coordinator or material-agent role. Verify exclusive ownership and ensure that any previous instance can no longer act before updating records or issuing new external actions. If ownership or required access is unresolved, pause the affected role and report the blocker.

## Record external actions

Before a state-changing external action, append an intent event to the acting role's append-only log. Include a stable event identifier, the planned action, and applicable task and attempt identifiers, input and configuration hashes, working directory, and expected artifacts. After its outcome is known, append a corresponding outcome event recording success or failure, any applicable scheduler identifier, and the resulting state. Keep agent activity records separate from scheduler and calculation outcomes.

## Reconcile before resuming

1. Reload the objective, role-specific guidance, pinned MatterSkills, applicable researcher decisions, and authoritative state. Replay only the role's own event log. A material agent reconciles its ledger with calculation files and scheduler records. The coordinator reconciles its ledger with compact material-agent reports and campaign-level resource and scheduler records.
2. For an intent with no recorded outcome, check whether the external action already happened. For a submission, use the approved reconciliation utility and scheduler evidence. If the matching job already exists, recover its scheduler identifier for the existing attempt. Append each verified outcome to the role's event log against the original intent and reconcile the ledger. Report any conflict or unresolved outcome and pause affected actions until it is resolved.
3. Preserve active work and validated artifacts. Retry only when reconciliation establishes that retrying will avoid duplicate work and the governing guidance permits it. Use the same stable task identifier and a new attempt identifier for an authorized retry. The coordinator reconciles any affected resource reservations from the recovered scheduler state and material-agent reports.

Resume the [coordinator workflow](../agenticmm-coordinator/SKILL.md) or the [material workflow](../agenticmm-material-agent/SKILL.md) after reconciliation, according to the recorded role.
