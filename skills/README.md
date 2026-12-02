# AgenticMM Markdown skills

Give this page to your agent as the starting point for a new or existing campaign. Supply the campaign objective, the materials to study, and the pinned MatterSkills for the workflow. Start with the coordinator skill.

Each agent must follow the rules for its assigned role. If an agent cannot enforce a required rule, it must pause the affected work and report the blocker.

| Skill | When to use it |
| --- | --- |
| [Coordinator](agenticmm-coordinator/SKILL.md) | Set up or resume a campaign, verify one persistent agent per material, and coordinate shared resources. |
| [Material agent](agenticmm-material-agent/SKILL.md) | Follow the supplied MatterSkills for one assigned material. The coordinator provides this skill to each material agent. |
| [Recovery](agenticmm-recovery/SKILL.md) | Reconcile the affected role’s records after an interruption or handoff before resuming work. |

## DefectSkills example

Supply a pinned DefectSkills release and start its material workflow from the workflow graph. Follow that release for the calculation directories and VASP pre-submission checks. Record the researcher-approved final reliability assessment and its acceptance criteria in the campaign setup manifest. After assignment, the material agent records those criteria in its material manifest.

Keep the material manifest, ledger, append-only event log, and operational locks and status files in `<material_root>/scripts/`, as required by DefectSkills. Keep the campaign-level records and coordinator ownership lock or lease in an approved campaign state directory outside all material calculation roots.

At the postprocessing handoff, route the decision on optional scientific validation through the coordinator and record the researcher's choice. If the researcher declines it, record it as skipped and follow the approved scope for thermodynamics and backup. Apply the final reliability checks approved by the researcher, including any checks specified in a reporting policy recorded in the manifest. If the applicable checks or acceptance criteria are missing, ask the researcher through the coordinator. A researcher-approved reporting policy may authorize reporting results with documented limitations. Declare validated completion only after the applicable final reliability assessment passes.
