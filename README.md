# LXLocal: Open-Evaluation & Custom Small Language Model Research

**Project Umbrella:** LXLocal (Independent Canadian AI Research, Ontario, Canada)  
**Research Instrument:** HarnOS v1.8.1 (Local-first multi-persona agent harness: *Ness* & *LX*)  
**Status:** Active R&D — Building sealed evaluations & verified trace pipelines (`LXLocal v1`)  
**License:** MIT (see LICENSE) for the evaluation harness and public recipes. Open-weight releases follow their base model terms.  

## What We Are Building
**LXLocal** is an independent research initiative to build a custom, locally-runnable AI model (`LXLocal`) that combines strong tool-use discipline, multi-domain reasoning (software engineering, creative/3D pipelines, and system operations), and distinct, controllable interaction styles (*Ness* and *LX*)—without relying on closed cloud APIs.

Rather than guessing or making unverified claims, we build in two measured phases:
1. **Phase 1 — `LXLocal v1` (Verified QLoRA Adaptation):** Fine-tuning an open-weight base model on consumer hardware (**NVIDIA RTX 4080 16 GB**) using exclusively container-verified execution traces, strict licence provenance, and fail-closed grading.
2. **Phase 2 — Custom From-Scratch Architecture Research:** Scaling from our verified data flywheel and evaluation suite into custom small-model pretraining (starting with a `300M–800M` dense baseline and sparse-MoE routing experiments) as compute grants are awarded.

## Core Research Question
Can a small, locally hosted model trained on **container-verified execution traces** and **multi-order blinded persona checks** reliably plan, use tools, and recover from errors across coding and creative workflows without reward hacking or losing factual accuracy?

## Methodology & Anti-Cheat Evaluation (`LXLocal/Eval`)
- **Fail-Closed Sandboxed Grading (in build; not yet validated):** The grader is being built. Once finished, every generated patch or tool action runs inside a rootless, network-disabled container (`--network=none`, read-only root, strict resource caps) with cryptographic SHA-256 verification so the model cannot edit or bypass tests.
- **Truth Before Taste:**
  - **Eval 1 (Execution & Recovery):** Root-cause diagnosis, diff discipline, retry loops, and hidden edge-case pass rates.
  - **Eval 2 (Blinded Persona Parity):** Dual-order `(A,B)` / `(B,A)` judging verifying that switching between *Ness* (collaborative) and *LX* (conduct-first operator) changes tone and autonomy defaults without ever altering facts or safety gates.
- **Reproducible Open Science:** Every run logs exact hardware, quantization, chat templates, and failure modes.

## Planned Public Releases
- [ ] `lxlocal-eval-v1`: Sealed multi-domain evaluation suite & anti-cheat container grader
- [ ] Verified trace schema & open dataset recipe (with strict teacher/licence provenance)
- [ ] `LXLocal v1` custom adapter weights & quantized GGUF model (released once it beats the base model outside confidence intervals)
- [ ] Phase 2 dense/MoE architecture baselines & honest failure notes

## Acknowledgments
*Non-commercial independent research. Compute provider acknowledgments (e.g., myresearchcloud.ca / Computing for Humanity) will be listed here as allocations are awarded.*

## Acknowledgments

This work was supported in part through compute resources provided by myresearchcloud.ca, a service of Computing for Humanity.
