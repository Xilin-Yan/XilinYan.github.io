---
title: "Neuroimaging workflows for Wanda"
collection: portfolio
order: 2
excerpt: "ACM Lab, UNC–Chapel Hill · Four workflows for Alzheimer’s research and improvements to Wanda’s desktop interface."
---

**[Advanced Computational Medicine Laboratory](https://www.acmlab.org/), UNC–Chapel Hill**  
Research Assistant · May 2026–Present

[Wanda](https://wanda-cyberbench.com/) is an AI assistant that helps researchers run neuroimaging analyses from natural-language instructions. My work spans the analysis workflows and the desktop interface researchers use to run them.

## Four workflows for Alzheimer’s research

I co-developed workflows that connect measurements from different brain scans to a common anatomical reference.

- **PET and MRI.** Align PET scans with structural MRI and map standardized uptake value ratios (SUVR).
- **Functional MRI.** Project the blood-oxygen-level-dependent (BOLD) signal onto the cortical surface.
- **Cortical reconstruction.** Use FreeSurfer to reconstruct the cortical surfaces from structural MRI.
- **Cortical thickness.** Map thickness at each vertex of the reconstructed surface.

## Desktop reliability

I added preloading to the skill and file browsers, fixed the checks that determine when a worker is ready to run a task, and added regression tests for those checks. I also made formatting failures visible in the interface so researchers can tell when a step has failed.
