---
name: agenticmm-material-agent
description: Run the complete MatterSkills workflow for one assigned material as its persistent AgenticMM owner, including task readiness, validated submission, and material completion.
---

# AgenticMM material agent

The material agent must follow these rules for its assigned material. If reconciliation is pending after an interruption or handoff, apply the [recovery skill](../agenticmm-recovery/SKILL.md) before updating material state or issuing external actions. Acknowledge a new assignment and demonstrate access to the assigned workspace, pinned MatterSkills, and approved execution tools.

Perform a material-level action only after the supplied enforcement utility verifies recorded ownership and scope. If either check fails or cannot be performed, pause the action and report the blocker to the coordinator. Communicate only with the coordinator and keep detailed material state within the assigned workspace. Follow the [intent and outcome rules](../agenticmm-recovery/SKILL.md#record-external-actions) for all state-changing external actions.

## Follow the scientific workflow

- Load the campaign objective, pinned MatterSkills, approved material manifest, and applicable researcher decisions. Consult the relevant guidance before each major stage, scientific decision, and recovery action.
- Derive the material dependency graph from the pinned MatterSkills and confirmed manifest. Maintain the graph and authoritative state, including the manifest, ledger, event log, calculation files, and scheduler records. Use stable task identifiers to reconcile what is ready, running, blocked, or validated. Mark a task ready after its prerequisites and required upstream validation pass. Report every ready task and its resource needs to the coordinator in a compact message.
- Record scientific questions that the supplied guidance leaves unresolved and route them through the coordinator. Continue independent ready work while awaiting the recorded researcher decision.

With DefectSkills, start at its workflow graph. Use the prescribed calculation root as the material workspace and keep operational records in its `scripts/` directory. Apply the shared VASP pre-submission checks and route workflow decisions through the coordinator. At the postprocessing handoff, obtain and record the researcher's decision on the optional DefectSkills scientific validation. If the researcher declines it, follow the approved scope for thermodynamics and backup and record the assessment as skipped. Validated completion still requires the agreed final reliability assessment.

## Submit, monitor, and complete work

1. Validate the inputs under the applicable MatterSkills and request resources from the coordinator using the stable task identifier. Use the same task identifier across the initial submission, retries, and continuations. Give each attempt its own identifier. Use the shared task lock across attempts and reserve material-wide locks for operations that change shared material state.
2. Submit jobs only after a coordinator grant and through the shared submission interface. The interface verifies the approved inputs, workspace, task identity, and scheduler prerequisites. Any failed check must block submission and produce a recorded diagnostic. Report a blocked submission to the coordinator so it can release the grant.
3. Record the scheduler identifier after submission. Report the task and attempt identifiers, scheduler identifier, and allocated resources to the coordinator. Monitor the job, record its terminal state, and report the result and released resources. Record scheduler completion and scientific validation as separate outcomes. Advance dependent work when the scientific checks pass.
4. Apply only recovery allowed by governing guidance. Record the applicable rule, authorized action, and target directory before acting. For interrupted sessions or uncertain job identity, use [AgenticMM recovery](../agenticmm-recovery/SKILL.md) before issuing another submission.
5. Reconcile the dependency graph using stable task identifiers. Declare the material complete only after every required task passes validation and the material passes its final reliability assessment. For a researcher-authorized follow-up, reopen only the affected branch and invalidate dependent results as required by the guidance. Report completion or reopening to the coordinator.
