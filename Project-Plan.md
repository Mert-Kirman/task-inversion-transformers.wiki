# CMPE 492: Project Plan - Zero-Shot Task Inversion via Transformer-Diffusion Hybrid
## Project Overview

The objective of this semester's work is to upgrade the existing Dual-CNMP (Conditional Neural Movement Primitive) architecture to a modern Generative AI pipeline. The goal remains solving the "Task Inversion" problem in robotics (e.g., observing a forward action to generate an inverse action) with a focus on zero-shot extrapolation to unseen object geometries (e.g., training on round pegs, inferring on square pegs).

This will be achieved by replacing standard Multi-Layer Perceptrons (MLPs) with Transformer (BERT-style) Encoders for sequence processing, and replacing deterministic decoders with Conditional Diffusion Models for trajectory generation.

## Phase 1: Environment Standardization & Baselines

**Goal:** Establish a rigorous, deterministic baseline using the legacy architecture to ensure fair ablation studies.
- Fix global random seeds across PyTorch, NumPy, and CUDA for exact reproducibility.
- Refactor the data pipeline to use standard PyTorch Dataset and DataLoader classes, separating paired and unpaired data streams.
- **Ablation Step 1:** Remove the linear combination mechanism from the Dual-CNMP and implement a direct Latent Alignment Loss (MSE between forward and inverse latent vectors) to prove latent space consistency.

## Phase 2: Sequence Modeling Upgrade (Transformer Encoders)

**Goal:** Improve the model's ability to extract geometric context from time-series sensor data (force, torque, pose).
- Implement a BERT-style Transformer Encoder to replace the existing MLP encoders.
- Develop a projection layer to map raw multi-modal sensor dimensions into continuous token embeddings.
- Implement Positional Encoding to retain the chronological structure of the robotic trajectories.
- Train and evaluate the "Transformer Encoder + MLP Decoder" hybrid.

## Phase 3: Generative AI Upgrade (Diffusion Decoders)

**Goal:** Replace the deterministic log-probability decoder with a probabilistic generation model for higher-fidelity trajectory synthesis.
- Implement a Conditional Diffusion Model (Denoising Diffusion Probabilistic Model - DDPM) adapted for 1D trajectory data.
- Establish a Dual-Diffusion training loop:
- Predictor Diffusion: Learns task inversion using paired data.
- Reconstructor Diffusion: Learns object geometry via self-supervision on unpaired data.
- Train the full "Transformer Encoder + Diffusion Decoder" pipeline.

## Phase 4: Evaluation & Ablation Study

**Goal:** Quantify the performance gains of the new architecture against the baseline.
- Conduct inference testing on both paired (round peg) and unpaired (square peg) datasets.
- Measure success using geometric tolerance criteria (calculating trajectory deviation at 5% and 10% spatial thresholds).
- Analyze the impact of latent alignment versus modality dropout.

## Phase 5: Final Documentation & Reporting

**Goal:** Wrap up the repository and prepare for the final defense.
- Finalize all GitHub Wiki documentation (architecture diagrams, setup instructions).
- Clean and comment the final codebase.
- Prepare the final CMPE 492 presentation and project report.