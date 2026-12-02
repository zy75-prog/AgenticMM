---
name: agenticmm-recovery
description: Reconcile AgenticMM state after an interruption, uncertain external action, or recorded role handoff, including scheduler reconciliation before retrying a submission.
---

# AgenticMM recovery

These rules are mandatory when recovering a coordinator or material-agent role. Obtain exclusive ownership of the role and verify that any previous instance can no longer act before updating records or issuing external actions. If ownership or required access is unresolved, pause the affected role and report the blocker.

## Coordinator ownership

Use runtime-enforced exclusive ownership or a shared atomic lock or lease keyed by campaign ID in the approved campaign state location. A shared lock or lease must be atomic across all authorized hosts. On takeover, acquire ownership after a verified release, recorded handoff, or lease expiration under the enforced ownership rules. The guarded interface must reject actions from previous owners when committing campaign-state writes, resource grants, and other state-changing coordinator actions. If the interface uses ownership tokens, issue a fresh token bound to the acquiring instance and reject stale tokens at each state change. Route all such actions through the guarded interface. If the previous instance can still act, pause coordinator actions and report the blocker. Reconcile outstanding intents and resource grants before issuing new actions, while preserving active material jobs.

## Record external actions

Use manifests for confirmed setup, ledgers for current execution state, and append-only event logs for transitions. Preserve authoritative state across interruptions so the same logical role can resume or be reassigned.

Before a state-changing external action, append an intent event to the acting role's append-only log. Include a stable event identifier, the planned action, and applicable task and attempt identifiers, input and configuration hashes, working directory, and expected artifacts. After its outcome is known, append a corresponding outcome event recording success or failure, any applicable scheduler identifier, and the resulting state. Keep agent activity records separate from scheduler and calculation outcomes.

## Reconcile before resuming

Report any reconciliation conflict before taking further action. If reconciliation cannot establish an outcome, report the ambiguity and keep the affected action paused until it is resolved.

1. Reload the objective, role-specific guidance, pinned MatterSkills, applicable researcher decisions, and authoritative state. Replay only the role's own event log. A material agent reconciles its ledger with calculation files and scheduler records. The coordinator reconciles its ledger with compact material-agent reports and campaign-level resource and scheduler records.
2. For an intent with no recorded outcome, check whether the external action already happened. For a submission, use the approved reconciliation utility and scheduler evidence. If the matching job already exists, recover its scheduler identifier for the existing attempt. Append each verified outcome to the role's event log against the original intent and reconcile the ledger.
3. Preserve active work and validated artifacts. Retry only when reconciliation establishes that retrying will avoid duplicate work and the governing guidance permits it. Use the same stable task identifier and a new attempt identifier for an authorized retry. The coordinator reconciles any affected resource reservations from the recovered scheduler state and material-agent reports.

Resume the [coordinator workflow](../agenticmm-coordinator/SKILL.md) or the [material workflow](../agenticmm-material-agent/SKILL.md) only after reconciliation resolves the blockers for the work being resumed.
