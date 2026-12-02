# AgenticMM

AgenticMM is a material-centered multi-agent architecture for scalable first-principles materials modeling. One persistent agent owns each material's workflow and scientific state, and one coordinator manages shared computing resources, communication, and campaign progress. Externally supplied MatterSkills define the scientific workflows.

<img src="figures/figure_1.png" alt="AgenticMM architecture" width="92%">

This repository accompanies:

Z. Yuan and G. Hautier, “AgenticMM: A Material-Centered Multi-Agent Architecture for Scalable First-Principles Materials Modeling,” arXiv:2611.29248 (2026).

Paper: [https://arxiv.org/abs/2611.29248](https://arxiv.org/abs/2611.29248)

## Repository contents

- [AgenticMM.pdf](AgenticMM.pdf) contains an introduction and the architecture and execution protocol (Sections II and III).
- [AgenticMM.tex](AgenticMM.tex) is the LaTeX source.
- [figures/](figures/) contains the architecture diagram.
- [Markdown skills](skills/agenticmm/SKILL.md) provide the coordinator, material-agent, and recovery instructions derived from Sections II and III.

## How to use

1. Open a new Codex chat.
2. Attach [AgenticMM.pdf](AgenticMM.pdf) and the MatterSkills for your workflow, such as [DefectSkills.pdf](https://github.com/zy75-prog/DefectSkills/blob/main/DefectSkills.pdf) for VASP-based point-defect calculations.
3. Send a request like this, replacing the bracketed text.

   > I want to study [property or scientific question] for [list of materials], using the AgenticMM architecture to implement the supplied MatterSkills. Set up one coordinator agent and one distinct material agent per material.

4. Answer the coordinator’s setup questions to specify the authorized computing environment, working directory, and any material-specific requirements.
5. Follow the readiness checks in Section III. Approve the campaign setup and verify the recorded agent assignments before authorizing calculations.

For the Markdown version, open this repository in Codex and ask it to start with [the AgenticMM coordinator skill](skills/agenticmm/SKILL.md). Supply the MatterSkills for your study and the same campaign request. Keep the `skills/` directory together so the coordinator, material-agent, and recovery instructions can link to one another.

## License

The documentation and architecture figure in this repository are licensed under CC BY 4.0. See [LICENSE.md](LICENSE.md) for the scope and attribution.
