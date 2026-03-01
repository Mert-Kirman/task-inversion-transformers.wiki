# Welcome to the documentation wiki for my CMPE 492 senior project

- **Project Title:** Task Inversion and Parameter Extrapolation via Transformer-Diffusion Models on the REASSEMBLE Dataset
- **Course:** CMPE 492 - Senior Project, Spring 2026
- **Institution:** Boğaziçi University, Department of Computer Engineering
- **Advisor:** Emre Uğur

## Overview
This repository houses the codebase for upgrading a legacy Conditional Neural Movement Primitive (Dual-CNMP) architecture into a modern Generative AI pipeline (Transformer Encoders + Conditional Diffusion Decoders). Applied to the REASSEMBLE dataset, the primary robotic focus is solving Task Inversion and Parameter Extrapolation.

Rather than inventing arbitrary physical behaviors for new objects, the architecture achieves zero-shot generation by aligning the latent representations of known, paired objects. It extracts the fundamental geometric relationship between a forward trajectory (e.g., "Insert") and its corresponding inverse trajectory (e.g., "Place"). By conditioning on continuous task parameters, the model successfully extrapolates this learned mapping to entirely unseen object geometries (unpaired data, for which we have the forward trajectories but not the inverse ones), guaranteeing that the generated inverse trajectories remain physically accurate and consistent for novel shapes.

## Table of Contents

Navigate through the wiki using the sidebar or the links below to understand the project's evolution and roadmap:

* **[[Project Plan]]** - Semester roadmap and deliverables.
* **[Milestones](https://github.com/Mert-Kirman/task-inversion-transformers/milestones)**