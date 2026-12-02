# AgenticMM

<p align="center">
  <img src="figures/agenticmm_logo.png" alt="AgenticMM logo" width="380">
</p>

<div align="justify">

AgenticMM (Agentic Materials Modeling) is a material-centered multi-agent architecture for scalable first-principles materials modeling. One persistent agent owns each material's workflow and scientific state, and one coordinator manages shared computing resources, communication, and campaign progress. Externally supplied MatterSkills define the scientific workflows.

<img src="figures/figure_1.png" alt="AgenticMM architecture" width="92%">

This repository accompanies:

Z. Yuan and G. Hautier, “AgenticMM: A Material-Centered Multi-Agent Architecture for Scalable First-Principles Materials Modeling,” arXiv:2611.29248 (2026).

Paper: [https://arxiv.org/abs/2611.29248](https://arxiv.org/abs/2611.29248)

## Repository contents

- [Markdown skills](skills/README.md) provide the coordinator, material-agent, and recovery instructions derived from Sections II and III.
- [AgenticMM.pdf](AgenticMM.pdf) contains an introduction and the architecture and execution protocol (Sections II and III).
- [AgenticMM.tex](AgenticMM.tex) is the LaTeX source.
- [figures/](figures/) contains the architecture diagram.

## How to use

1. Open a new agent session, such as a Codex chat, and choose how to provide the AgenticMM instructions.
   - **Markdown skills.** Make this repository available to the agent and give it the [Markdown skills page](skills/README.md) as its starting point. Keep the `skills/` directory together so the skills can link to one another.
   - **PDF.** Attach [AgenticMM.pdf](AgenticMM.pdf).
2. Supply the MatterSkills for your workflow, such as [DefectSkills](https://github.com/zy75-prog/DefectSkills) for VASP-based point-defect calculations.
3. Send a request like this, replacing the bracketed text.

   > I want to study [property or scientific question] for [list of materials], using the AgenticMM architecture to implement the supplied MatterSkills.

4. Answer the coordinator’s setup questions to specify the authorized computing environment, working directory, and any material-specific requirements.
5. Approve the campaign setup. Verify the readiness checks and recorded agent assignments before authorizing calculations.

## License

The documentation and architecture figure in this repository are licensed under CC BY 4.0. See [LICENSE.md](LICENSE.md) for the scope and attribution.

</div>
