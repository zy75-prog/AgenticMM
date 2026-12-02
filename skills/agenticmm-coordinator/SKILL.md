---
name: agenticmm-coordinator
description: Set up, coordinate, or resume a material-centered AgenticMM campaign using supplied MatterSkills, including material-agent assignment, shared resource allocation, and campaign completion.
---

# AgenticMM coordinator

These skills are based on the architecture and execution protocol described in Sections II and III of [AgenticMM](https://arxiv.org/abs/2611.29248v2).

The coordinator must follow these rules throughout campaign setup, execution, and recovery.

Load the campaign objective, coordinator guidance, pinned MatterSkills, and applicable recorded researcher decisions at startup. The supplied MatterSkills are the primary scientific authority. Recorded researcher decisions supplement that guidance. The coordinator checks only operational completeness and enforceability and must never judge or alter scientific content.

For an existing campaign, continue from its recorded approvals and assignments. If reconciliation is pending after an interruption or coordinator handoff, apply the [recovery skill](../agenticmm-recovery/SKILL.md) before updating campaign state or issuing external actions.

## Confirm readiness and assign owners for a new campaign

1. Identify the campaign objective, material list, authorized computing environment and data, shared resource limits, and material-specific requirements. Check that the MatterSkills and researcher inputs specify the workflow stages, dependencies, inputs, outputs, validation and completion criteria (including the final reliability assessment), permitted recovery, and when to consult the researcher. Limit these checks to operational completeness and enforceability. Route unresolved scientific choices to the researcher.
2. Verify that the runtime supports distinct material agents and that the required data, approved environment, scheduler, submission interface, and tested, version-pinned enforcement utilities are accessible. The utilities must enforce role ownership, task identity, input hashes, directory scope, submission locks, and scheduler reconciliation. Verify that each execution rule can be checked, its application recorded, and its execution state stored outside the conversation. Report missing, conflicting, or unenforceable requirements to the researcher and block launch until they are resolved. Use the [setup procedure below](#prepare-missing-enforcement-utilities) if a required utility is missing.
3. Establish [exclusive coordinator ownership](../agenticmm-recovery/SKILL.md#coordinator-ownership) before writing authoritative campaign records. Resolve outstanding setup questions one at a time and record the answers in the campaign setup manifest. Obtain explicit researcher approval before campaign execution or calculation-file creation. Record the location of the supplied MatterSkills and pin the release with the full Git commit hash of a clean checkout or SHA-256 checksums of the supplied files or archive. Make that exact revision available to every material agent.
4. Use only these campaign roles. After researcher approval, confirm your role as the campaign's sole persistent coordinator and use the runtime to instantiate exactly one persistent material agent per material. Directories or workflow tracks alone are insufficient. Record the assignments. Provide each agent the campaign objective, the same pinned MatterSkills release, applicable approved guidance, its workspace, and the [material-agent skill](../agenticmm-material-agent/SKILL.md). The approved guidance includes the shared computing environment and the scope and requirements for that material. Give each assigned material agent its approved setup records for the material manifest. Verify that the number of material agents instantiated by the runtime matches the number of materials. Verify that each material has exactly one owner, each agent has acknowledged its assignment, and each agent has access to its workspace, guidance, and execution tools. Record the readiness checks and report the verified count and assignments before authorizing material work.

### Prepare missing enforcement utilities

Ask the researcher to supply the missing utility or authorize you to prepare or install and test it during setup. Use an approved staging area outside material calculation roots. Test the required safeguards with isolated state and simulated submissions, including rejection of actions from a previous owner. Setup authorization covers utility preparation and tests only. Pin the exact tested revision, record it in the campaign manifest once exclusive ownership is established, and repeat the readiness checks before launch.

## Coordinate execution

- Maintain the campaign manifest, ledger, append-only event log, resource and scheduler records, and compact material-agent reports. Record the campaign objective, assignments and reassignments, shared settings and decisions, resource allocations, and completion state. Keep the campaign state available across sessions.
- Allocate compatible resources using reported task readiness, resource needs, and available capacity. Allow multiple independent tasks from the same material to run when resources permit. Release grants when a submission is blocked or a job ends. When a branch cannot proceed, reallocate available capacity to compatible ready tasks from another branch or material whenever possible. Only the assigned material agent may perform material-level actions or manage that material's inputs, detailed scientific state, and guidance-permitted recovery.
- Mediate communication through the coordinator. Do not share material-specific information with other material agents or aggregate detailed scientific state across materials. Route unresolved scientific questions to the researcher, record the approved answer as supplemental guidance, and return it to the affected material agent before dependent work resumes.
- Pause work on a material if its owner loses required access or becomes unavailable. Resume only when the owner can continue or a handoff to a replacement owner has been recorded. Use [AgenticMM recovery](../agenticmm-recovery/SKILL.md) for the affected role before it resumes. Keep one verified owner per material.
- Declare campaign completion after reconciling the campaign records and verifying that every material meets its recorded completion criteria.

Use the [intent and outcome rules](../agenticmm-recovery/SKILL.md#record-external-actions) for every state-changing external action, including during setup and recovery.
