# Hi, I'm Heidi Wang 👋

**Registered nurse building the unglamorous infrastructure that makes AI safe in the real world: CUDA kernels, distributed-training debuggers, and clinical AI evals.**

BSN + Taiwan RN · E.E. background · based in San Jose, CA

## Watch my work / 看我的作品

| Project · 專案 | Video · 影片 | What you'll see · 你會看到 |
|---|---|---|
| [Workload Validation Loop](https://github.com/HW0006/workload-validation-loop-showcase) | [▶ Real run (2:32)](https://drive.google.com/file/d/11Tm5bqkH4M3cnZpaPzrSLGBO9NbfQCn1/view) | Finds the commit that broke training code, proves the fix, escalates noise to a person · 找出弄壞訓練程式的提交、證明修正有效、把雜訊交給人判斷 |
| [fast-lane-eval](https://github.com/HW0006/fast-lane-eval-showcase) | [▶ Demo (0:49)](https://drive.google.com/file/d/1frk_CkfkkzKEc9c60ZKLb9tou8aR5eJa/view) | Blocks a planted sycophantic model update; passes the real one · 擋下故意埋入的討好型模型更新，放行真實的更新 |
| [Triage ATS](https://github.com/HW0006/triage-ats-showcase) | [▶ Demo (0:31)](https://drive.google.com/file/d/19qalNSTP625iqxhaDXx6KbR9LV-iI1FB/view) | Ranks resumes with a reason for every score, searches in English and Chinese · 排序履歷並說明每個分數的理由，可中英文搜尋 |
| [Code RL Reward Server](https://github.com/HW0006/code-rl-reward-server-showcase) | [▶ Live dashboard](https://drive.google.com/file/d/1ECNVgyxZT0ykt5j-YNCaEQap3xUKNPer/view) | Stays fast under twice its capacity by turning extra work away · 在兩倍負載下拒絕多餘工作，保持速度 |

[![fast-lane-eval blocking a planted sycophantic update](https://github.com/HW0006/fast-lane-eval-showcase/raw/main/images/demo.gif)](https://drive.google.com/file/d/1frk_CkfkkzKEc9c60ZKLb9tou8aR5eJa/view)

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
- [fast-lane-eval](https://github.com/HW0006/fast-lane-eval-showcase) — safety gate that blocks a model update when it gets clearly worse

Full projects live in private repos; public showcases above share the summary, results, and limits — no code.

## Elsewhere

- 🌐 [[Personal Web](https://heidi-wang-portfolio.netlify.app/)]
- 🏕️ ([Hi;)](https://x.com/heidixwang)
  

---

© 2026 Han Yu (Heidi) Wang · First published 2026-12-07 · License: CC BY 4.0 (see [LICENSE](LICENSE))
