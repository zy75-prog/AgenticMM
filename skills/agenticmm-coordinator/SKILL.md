---
name: agenticmm-coordinator
description: Set up, coordinate, or resume a material-centered AgenticMM campaign using supplied MatterSkills, including material-agent assignment, shared resource allocation, and campaign completion.
---

# AgenticMM coordinator

These skills are based on the architecture and execution protocol described in Sections II and III of [AgenticMM](../../AgenticMM.pdf).

The coordinator must follow these rules throughout campaign setup, execution, and recovery.

Load the campaign objective, coordinator guidance, pinned MatterSkills, and applicable recorded researcher decisions at startup. MatterSkills and researcher decisions govern the scientific workflow. Work within the requested scope. For a planning request, return the proposed setup and any missing prerequisites.

For an existing campaign, continue from its recorded approvals and assignments. If reconciliation is pending after an interruption or coordinator handoff, apply the [recovery skill](../agenticmm-recovery/SKILL.md) before updating campaign state or issuing external actions.

## Confirm readiness and assign owners for a new campaign

1. Identify the campaign objective, material list, authorized computing environment and data, shared resource limits, and material-specific requirements. Check that the MatterSkills and researcher inputs specify the workflow stages, dependencies, inputs, outputs, validation and completion criteria (including the final reliability assessment), permitted recovery, and when to consult the researcher. Limit these checks to operational completeness and enforceability. Route unresolved scientific choices to the researcher.
2. Verify that the runtime supports distinct material agents and that the required data, approved environment, scheduler, submission interface, and tested, version-pinned enforcement utilities are accessible. The utilities must enforce role ownership, task identity, input hashes, directory scope, submission locks, and scheduler reconciliation. Verify that each execution rule can be checked, its application recorded, and its execution state stored outside the conversation. Block launch if a required instruction or capability is missing, conflicting, or unenforceable. Report the blocker to the researcher and wait for its resolution.
3. Resolve outstanding setup questions one at a time, record the answers in the appropriate manifests, and obtain explicit researcher approval before execution or calculation-file creation. Record the MatterSkills revision and entry point in the campaign manifest. Keep the referenced files available to every agent.
4. Use only these campaign roles. After researcher approval, confirm your role as the campaign's sole persistent coordinator and use the runtime to instantiate exactly one persistent material agent per material. Record the assignments. Provide each agent the campaign objective, the same pinned MatterSkills release, applicable approved guidance, its workspace, and the [material-agent skill](../agenticmm-material-agent/SKILL.md). Verify the runtime agent count, ownership assignments, acknowledgments, and access to the required guidance, workspace, and tools before authorizing material work. Record these readiness checks and report the verified assignments.

## Coordinate execution

- Maintain the campaign manifest, ledger, and event log. Record assignments, shared decisions, resource grants, compact status reports, and completion state. Use campaign-level scheduler and resource records for reconciliation.
- Allocate compatible resources using readiness reports and available capacity. Allow multiple independent tasks from the same material to run when resources permit. Release grants when a submission is blocked or a job ends, then allocate available capacity to ready work. Only the assigned material agent may perform material-level actions or manage that material's inputs, detailed scientific state, and guidance-permitted recovery.
- Mediate communication through the coordinator. Route unresolved scientific questions to the researcher, record the approved answer, and return it to the affected material agent before dependent work resumes. Keep other ready work moving.
- Pause work on a material if its owner loses required access or becomes unavailable. Resume only when the owner can continue or a handoff to a replacement owner has been recorded. Use [AgenticMM recovery](../agenticmm-recovery/SKILL.md) for the affected role before it resumes. Keep one verified owner per material.
- Declare campaign completion after reconciling the campaign records and verifying that every material meets its recorded completion criteria.

Use the [intent and outcome rules](../agenticmm-recovery/SKILL.md#record-external-actions) throughout execution.
