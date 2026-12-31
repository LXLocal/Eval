# LXLocal: Open-Evaluation & Custom Local Model Lineup

**Organization:** LXLocal (Independent Canadian AI Research, Ontario, Canada)  
**Research Instrument:** HarnOS (Local-first multi-persona agent harness: *Ness* & *LX*)  
**Status:** Active R&D — Sealed evaluations, verified trace pipelines, and custom speech adaptation  
**License:** MIT (see LICENSE) for the public evaluation harness and recipes. Open-weight releases follow their base model terms.

---

## The 3-Model Lineup

LXLocal is building a focused trio of locally runnable models sharing one evaluation standard — **truth before taste**:

- **LXLux** *(flagship model, repo private during R&D)* — Flagship local-first operator and coding/systems model built on verified execution traces, legal decontaminated code pretraining, and fail-closed diff evaluation.
- **LX-Ness** *(collaborative model, repo private during R&D)* — Collaborative planning and creative-workflow companion designed to pair with LXLux under dual-order blinded persona parity checks (changing tone and autonomy defaults without altering facts or safety gates).
- **LXVerba** *(voice-for-builders model, repo private during R&D)* — Low-latency local speech-to-text tuned for developer syntax (Git flags, Windows paths, file extensions, GGUF/ONNX terminology, and repo identifiers) with zero-VRAM streaming support.

---

## Core Research Question

Can small, locally hosted models trained on **container-verified execution traces**, **clean license-audited corpora**, and **paired spoken-to-syntax speech data** reliably plan, dictate, use tools, and recover from errors on consumer hardware — without reward hacking or losing factual accuracy?

---

## Verified Milestones (2026-12)

### Code-Repair Evaluation & v2 Pipeline (`LXLux` / `LX-Ness` foundation)

An independent v2 audit caught and fixed defects in the earlier prototype (which actually scored **0/45 PASS** on strict evaluation due to random initialization, a 2K per-run tokenizer, data leakage, and a diff-extractor bug):

- **Byte-faithful diff extraction:** Fixed `extract_unified_diff` stripping trailing whitespace-only context lines (previously rejected ~7% of valid answers: 21/300 sampled gold targets). Gold targets now pass **150/150** through the extraction path.
- **Persistent 16K code-aware BPE tokenizer:** Trained once and SHA-pinned (`5c9a4add…`), achieving **3.75–4.03 chars/token** held-out (~2.1× denser than v1).
- **Decontaminated legal pretraining corpus:** **169.9M train tokens** (`Stack-Edu Python` 109.1M, `FineWeb-Edu` 32.2M, `commitpackft` 13.0M, `OpenCodeInstruct` 12.8M, `PEPs` 2.8M) — every source pinned, license-filtered, secret-scrubbed, e-mail-redacted, and decontaminated. No proprietary frontier-model outputs included.
- **Mutation-repair trace factory:** **26,679** executed-and-verified repair traces (**18,472** after strict full-surface decontamination) across 15 mutation kinds, replacing 68 earlier examples.
- **Held-out model selection:** `eval_mut` (**112** test tasks) + `eval_mut_dev` (**38** selection tasks); gold **150/150 PASS**, no-op control **0/150**.
- **Test suite:** **29 passed, 1 skipped** (including Job-Object memory-cap isolation against runaway mutants).
- **Strict honesty:** Local runs use `--sandbox local-unsafe` (`promotion_eligible=False` by design) until the rootless container grader is validated end-to-end.

### Speech-for-Builders First Fine-Tune (`LXVerba`)

First BF16 LoRA fine-tune of `openai/whisper-large-v3-turbo` (`r=16, alpha=32`, 4 epochs, `208.0s` on NVIDIA RTX PRO 6000 Blackwell, `19.31 GB` peak VRAM, exported to CTranslate2 **INT8** `faster-whisper` bundle):

- **Dataset (`560` clips, strict unique-target hold-out):** `462` train (`350` multi-voice synthetic builder + `112` `LibriSpeech` clean replay) / `98` val (`70` builder + `28` replay).
- **Builder Val WER:** `40.72%` → **`12.43%`** (**−28.29 pts**); CER `9.40%` → **`3.78%`**; exact syntax match `2.9%` → **`40.0%`**.
- **Overall Val WER:** `27.12%` → **`7.63%`** (**−19.49 pts**); CER `7.19%` → **`2.62%`**; exact match `7.1%` → **`53.1%`**.
- **LibriSpeech Replay WER (anti-forgetting):** `8.44%` → **`1.03%`** (**−7.41 pts**).
- **Exported bundle:** `649.6 MB` compressed CTranslate2 INT8 (`model.bin` 814 MB).

*Note: Initial `LXVerba` v1 evaluation uses synthetic multi-voice TTS (`edge-tts`) + `LibriSpeech` replay. Next step adds real developer microphone anchor clips to close the studio-to-desk acoustic gap.*

---

## Methodology & Anti-Cheat Evaluation

- **Fail-Closed Sandboxed Grading (in build):** Every generated patch or tool action is targeted to run inside a rootless, network-disabled container (`--network=none`, read-only root, strict resource caps) with cryptographic SHA-256 verification.
- **Truth Before Taste:**
  - **Eval 1 (Execution & Recovery):** `pass@1-greedy` reported always; `--best-of N` selects via visible tests only; oracle `--samples-k` explicitly labelled as an upper bound.
  - **Eval 2 (Blinded Persona Parity):** Dual-order `(A,B)` / `(B,A)` judging verifying that switching between *LX-Ness* (collaborative) and *LXLux* (operator) changes style and autonomy defaults without ever altering facts or safety gates.
  - **Eval 3 (Developer Speech Syntax):** Separate held-out WER/CER/exact-syntax-match reporting on builder syntax and clean English replay buffers to catch catastrophic forgetting immediately.

---

## Roadmap

- [x] Triage v1 baseline & fix byte-faithful diff extraction (`150/150` gold pass)
- [x] Build persistent 16K code-aware BPE tokenizer & 169.9M-token legal corpus
- [x] Generate 18,472 decontaminated mutation-repair traces
- [x] First `LXVerba` BF16 LoRA → CTranslate2 INT8 fine-tune (`40.72%` → `12.43%` builder WER)
- [ ] Run full `LXLux` pretrain + SFT + held-out `eval_mut` benchmark
- [ ] Validate rootless Docker/Podman promotion path (`promotion_eligible=True`)
- [ ] Add real microphone anchor clips to `LXVerba` & benchmark local CPU latency
- [ ] Run dual-order blinded parity suite for `LX-Ness` vs `LXLux`

---

## Acknowledgments

*Independent non-commercial research. Every run logs exact hardware, quantization, data provenance, and failure modes.*

This work was supported in part through compute resources provided by myresearchcloud.ca, a service of Computing for Humanity.
