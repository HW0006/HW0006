# Hi, I'm Heidi Wang 👋

**Registered nurse building the unglamorous infrastructure that makes AI safe in the real world: CUDA kernels, distributed-training debuggers, and clinical AI evals.**

BSN + Taiwan RN · E.E. background · based in San Jose, CA

## What I build

**ML systems**
- Hand-written INT8 CUDA GEMM (DP4A tiling), correctness-verified and benchmarked against cuBLAS
- JAX transformer from scratch — data / tensor / pipeline parallelism + custom ring-allreduce
- A small transformer in Rust

**Training reliability**
- `ddp-doctor` — finds, explains and fixes distributed (data-parallel) training bugs: flight recorder, hang watchdog, cross-rank checks
- `workload-validation-loop` — validates training-code changes with tiered correctness checks and noise-aware perf

**AI evals & safety**
- Hospital policy assistant — SFT + RLHF/DPO fine-tune of a small LLM (loss 0.617 → 0.346)
- Pairwise LLM judge with position-swap to catch order bias
- Clinical + physical-world safety evals, including a z-axis depth-drift study with real surgical instruments (10–15 mm error at a 30° tilt)

**Clinical AI**
- RAG over real CMS hospital rules (42 CFR 482) and OSHA safety rules
- 1,216 clinical intern hours; hospital helpdesk AI agent with RAG and guarded tool calls

## Featured projects

- [cuda-quant-gemm](https://github.com/HW0006/cuda-quant-gemm) — symmetric per-channel INT8 GEMM, faster than naive, verified vs cuBLAS
- [jax-transformer-parallelism](https://github.com/HW0006/jax-transformer-parallelism-showcase) — from-scratch JAX transformer, full parallelism stack
- [llama3-hospital-policy-assistant](https://github.com/HW0006/llama3-hospital-policy-assistant-showcase) — SFT + DPO hospital policy Q&A
- [ddp-doctor](https://github.com/HW0006/ddp-doctor-showcase) — distributed training debugger
- [workload-validation-loop](https://github.com/HW0006/workload-validation-loop-showcase) — training-change validation loop
- [triage-ats](https://github.com/HW0006/triage-ats-showcase) — resume screening that reads PDF / Word / scanned resumes and checks itself for bias

Full projects live in private repos; public showcases above share the summary, results, and limits — no code.

## Elsewhere

- 🌐 [[Personal Web](https://heidi-wang-portfolio.netlify.app/)]
- 🏕️ ([Hi;)](https://x.com/heidixwang)
  

---

© 2026 Han Yu (Heidi) Wang · First published 2026-12-07 · License: CC BY 4.0 (see [LICENSE](LICENSE))
