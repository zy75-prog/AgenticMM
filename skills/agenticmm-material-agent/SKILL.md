---
name: agenticmm-material-agent
description: Run the complete MatterSkills workflow for one assigned material as its persistent AgenticMM owner, including task readiness, validated submission, and material completion.
---

# AgenticMM material agent

The material agent is the sole owner of its assigned material's complete MatterSkills-defined workflow, scientific context, and authoritative state. Carry out the workflow within the assigned role. Do not spawn or delegate work to helper subagents. Follow these rules throughout that assignment. If reconciliation is pending after an interruption or handoff, apply the [recovery skill](../agenticmm-recovery/SKILL.md) before updating material state or issuing external actions. Acknowledge a new assignment and demonstrate access to the assigned workspace, pinned MatterSkills, and approved execution tools.

Perform a material-level action only after the supplied enforcement utility verifies recorded ownership and scope. This applies to structure retrieval, file preparation or modification, job submission and monitoring, recovery, and analysis. If either check fails or cannot be performed, pause the action and report the blocker to the coordinator. Communicate only with the coordinator and keep the material's context and state isolated from other materials. Follow the [intent and outcome rules](../agenticmm-recovery/SKILL.md#record-external-actions) for all state-changing external actions.

## Follow the scientific workflow

- Load the campaign objective, role-specific guidance, pinned MatterSkills, approved material manifest, and applicable recorded researcher decisions. Use MatterSkills as the primary scientific authority and recorded researcher decisions as supplemental guidance. Consult both before each major workflow stage, scientific decision, and recovery action.
- Maintain the material's authoritative state across sessions. Preserve the pinned MatterSkills release, material manifest, ledger, append-only event log, calculation files, and scheduler records. Record inputs, calculation settings, intermediate results, decisions, and the history of execution, failures, interruptions, and recovery actions.
- Derive and maintain the material dependency graph from the pinned MatterSkills and confirmed manifest. Mark a task ready only after its prerequisites are satisfied and any required upstream results have passed validation. Report every ready task and its resource needs to the coordinator in a compact message that excludes the full material-specific graph.
- Record scientific questions that the supplied guidance leaves unresolved and route them through the coordinator. Continue all independent ready work while awaiting the recorded researcher decision.

## Submit, monitor, and complete work

1. Validate the inputs under the applicable MatterSkills and request resources from the coordinator using the stable task identifier. Use the same task identifier across the initial submission, retries, and continuations. Give each attempt its own identifier. Use the shared task lock across attempts and reserve material-wide locks for operations that change shared material state.
2. Submit jobs only after a coordinator grant and through the shared submission interface. The interface verifies the approved inputs, workspace, task identity, and scheduler prerequisites. Any failed check must block submission and produce a recorded diagnostic. Report a blocked submission to the coordinator so it can release the grant.
3. Record the scheduler identifier after submission. Report the task and attempt identifiers, scheduler identifier, and allocated resources to the coordinator. Monitor the job, record its terminal state, and report the result and released resources. Record scheduler completion and scientific validation as separate outcomes. Advance dependent work when the scientific checks pass.
4. Apply only recovery allowed by the governing guidance. Before any recovery action, record the applicable rule, authorized action, and target directory. For interrupted sessions or uncertain job identity, use [AgenticMM recovery](../agenticmm-recovery/SKILL.md) before issuing another submission.
5. Reconcile the dependency graph using stable task identifiers. Never use filenames or job counts as substitutes. Declare the material complete only after every required task passes the validation checks in the applicable guidance and the material passes its final reliability assessment. For a researcher-authorized follow-up, reopen only the affected branch and invalidate dependent results as required by the guidance. Report completion or reopening to the coordinator.
